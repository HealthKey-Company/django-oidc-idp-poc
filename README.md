# Django OIDC Identity Provider PoC

A proof-of-concept Django application that acts as an OpenID Connect (OIDC) Identity Provider (IdP), designed to be integrated with a Next.js application.

## Overview

This Django app provides OIDC endpoints that can be used to authenticate users. The Next.js application can proxy requests to this Django service, which handles all OIDC/OAuth2 flows.

## Features

- OpenID Connect 1.0 compliant
- OAuth2 Authorization Code flow
- Discovery endpoint (`.well-known/openid-configuration`)
- Userinfo endpoint
- Token introspection (optional)
- Dockerized setup with PostgreSQL
- CORS configured for Next.js integration

## Architecture

```
Next.js App (Port 3000)
    ↓ (proxies auth requests)
Django OIDC IDP (Port 8000)
    ↓ (uses)
PostgreSQL (Port 5433)
```

## Prerequisites

- Docker and Docker Compose
- Or Python 3.11+ and PostgreSQL for local development

## Quick Start

### Using Docker Compose (Recommended)

1. Clone or copy this repository

2. Build and start the services:
```bash
docker-compose up --build
```

3. Run migrations (if not auto-run):
```bash
docker-compose exec web python manage.py migrate
```

4. Create a superuser (optional, for admin access):
```bash
docker-compose exec web python manage.py createsuperuser
```

5. The Django app will be available at `http://localhost:8000`
   - Admin panel: `http://localhost:8000/admin`
   - OIDC discovery: `http://localhost:8000/openid/.well-known/openid-configuration`

### Local Development (without Docker)

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up PostgreSQL database

3. Set environment variables:
```bash
export POSTGRES_DB=oidc_idp
export POSTGRES_USER=oidc_user
export POSTGRES_PASSWORD=oidc_pass
export POSTGRES_HOST=localhost
export POSTGRES_PORT=5432
export SECRET_KEY=your-secret-key
export SITE_URL=http://localhost:8000
```

4. Run migrations:
```bash
python manage.py migrate
```

5. Create superuser:
```bash
python manage.py createsuperuser
```

6. Start the server:
```bash
python manage.py runserver
```

## Configuration

### Environment Variables

- `SECRET_KEY`: Django secret key (required)
- `DEBUG`: Enable debug mode (default: True)
- `ALLOWED_HOSTS`: Comma-separated list of allowed hosts
- `SITE_URL`: Base URL of the IDP service (default: http://localhost:8000)
- `POSTGRES_DB`: Database name (default: oidc_idp)
- `POSTGRES_USER`: Database user (default: oidc_user)
- `POSTGRES_PASSWORD`: Database password (default: oidc_pass)
- `POSTGRES_HOST`: Database host (default: db for Docker, localhost otherwise)
- `POSTGRES_PORT`: Database port (default: 5432)
- `CORS_ALLOWED_ORIGINS`: Comma-separated list of allowed CORS origins

### Setting Up an OIDC Client

1. Access the Django admin panel at `http://localhost:8000/admin`

2. Log in with your superuser credentials

3. Navigate to "Oidc provider" → "Clients"

4. Click "Add Client" and configure:
   - **Name**: A descriptive name for your client
   - **Client Type**: "Confidential" (for server-to-server)
   - **Response Types**: Select "code" (Authorization Code flow)
   - **Redirect URIs**: Add your callback URL (e.g., `http://your-app/callback`)
   - **Client ID** and **Client Secret**: These will be generated automatically
   - **Scope**: Select appropriate scopes (openid, profile, email)

5. Save the client and note the **Client ID** and **Client Secret**

## OIDC Endpoints

Once running, the following endpoints are available:

- **Discovery**: `GET /.well-known/openid-configuration` (or `/openid/.well-known/openid-configuration`)
- **Authorization**: `GET /openid/authorize/`
- **Token**: `POST /openid/token/`
- **Userinfo**: `GET /openid/userinfo/`
- **JWKS**: `GET /openid/jwks/`

The discovery endpoint provides all endpoint URLs and configuration automatically, making integration easier.

## Integration

To integrate this OIDC IDP with your application, you'll need to:

1. Configure an OIDC client in your application with:
   - `iss`: The base URL of this IDP (e.g., `http://localhost:8000`)
   - `client_id`: From the client created in Django admin
   - `client_secret`: From the client created in Django admin

2. Use the discovery endpoint (`/.well-known/openid-configuration`) to automatically find all OIDC endpoints

3. Your application can then:
   - Fetch the discovery document from `{iss}/.well-known/openid-configuration`
   - Extract `authorization_endpoint`, `token_endpoint`, `userinfo_endpoint`
   - Use these endpoints for the OIDC flow

## User Authentication Options

Since users will already be authenticated in your Next.js application, you have two options for how the Django OIDC IDP handles user authentication:

### Option 1: Back-Channel Session Creation (API-Based)

**How it works:**
- Next.js calls a Django API endpoint to create a session before redirecting to authorization
- Django creates/updates the user and establishes a session
- When the authorization endpoint is accessed, the user already has a Django session

**Flow:**
```
1. User is authenticated in Next.js (via their third-party IDP)
2. Next.js calls: POST /api/session/create
   - Passes user info (email, name, etc.) from their authentication
   - Secured with shared secret/API key
3. Django creates/updates user + creates session
4. Next.js redirects user to: /openid/authorize/...
5. Django sees user is already authenticated (has session)
6. Authorization proceeds without additional login
```

**Pros:**
- Simple to implement (adds one API endpoint)
- No changes to django-oidc-provider
- Flexible - can accept user info in any format
- Works regardless of Next.js's authentication provider

**Cons:**
- Requires maintaining an API key/shared secret
- Next.js must make an additional API call before authorization
- Django manages its own user database

**Implementation Notes:**
- Would need to add `/api/session/create` endpoint to Django
- Accepts user identity from Next.js (email, name, etc.)
- Creates Django user account if needed
- Creates Django session for the user
- Secured with API key or shared secret

### Option 2: Integrate with the Same Third-Party IDP

**How it works:**
- Django uses the same third-party IDP that Next.js uses (e.g., Auth0, Okta, etc.)
- Django authenticates users via that third-party IDP
- No separate user database needed in Django
- Users authenticate once with the third-party IDP

**Flow:**
```
1. User is authenticated in Next.js (via Third-Party IDP)
2. Next.js redirects to Django: /openid/authorize/...
3. Django checks if user is authenticated with Third-Party IDP
   - Not authenticated? → Redirects to Third-Party IDP login
   - Authenticated? → Proceeds with authorization
4. django-oidc-provider issues authorization code
5. Redirects back to the configured callback URL
```

**Pros:**
- Single source of truth for authentication (third-party IDP)
- Users don't need separate Django accounts
- Django doesn't manage user passwords
- Better security (leverages third-party IDP's security)
- Users authenticate once, works everywhere
- More standard OIDC/OAuth2 pattern

**Cons:**
- More complex setup (requires configuring Django with third-party IDP)
- Requires third-party IDP credentials
- Django depends on external authentication service
- Need to handle user sync/mapping

**Implementation Notes:**
- Use `mozilla-django-oidc` package for authentication
- Configure Django to authenticate against the third-party IDP
- Django users are created/updated based on third-party IDP authentication
- django-oidc-provider uses these authenticated users for authorization
- Requires:
  - Third-party IDP client credentials
  - OIDC/OAuth2 configuration
  - User mapping logic (third-party IDP → Django user)

## Next.js Integration Options

### Option 1: Proxy via Next.js API Routes

Create Next.js API routes that proxy requests to the Django service:

```javascript
// pages/api/auth/[...oidc].js or app/api/auth/[...oidc]/route.js
export default async function handler(req, res) {
  const oidcPath = req.query.oidc.join('/');
  const djangoUrl = `http://localhost:8000/openid/${oidcPath}`;
  
  const response = await fetch(djangoUrl, {
    method: req.method,
    headers: req.headers,
    body: req.method !== 'GET' ? JSON.stringify(req.body) : undefined,
  });
  
  const data = await response.json();
  res.status(response.status).json(data);
}
```

### Option 2: Direct Access

Allow your application to directly access the Django service at its URL (e.g., `http://localhost:8000` or your deployed URL).

## Development Notes

- This is a **Proof of Concept** and should be hardened for production
- Add proper error handling and logging
- Configure proper CORS policies for your deployment
- Use environment variables for all secrets
- Consider adding rate limiting
- Set up proper SSL/TLS certificates in production
- The `SITE_URL` setting is important for generating correct discovery documents

## Production Considerations

- Use a production WSGI server (Gunicorn, uWSGI) instead of `runserver`
- Set up proper database backups
- Configure HTTPS/TLS
- Use strong secret keys
- Set `DEBUG=False`
- Configure proper logging
- Set up monitoring and alerting
- Review and configure OIDC security settings

## License

This is a PoC created for demonstration purposes.
