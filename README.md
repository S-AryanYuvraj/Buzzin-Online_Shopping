# Buzzin Online Shopping

An e-commerce app I built with a Spring Boot backend and a React
frontend. Buyers browse products and pay through Razorpay; sellers list
products with images. The backend uses PostgreSQL (not MySQL), Spring
Security with JWT and BCrypt, and Cloudinary for product images. Order
totals are worked out on the server and Razorpay payments are checked
with HMAC-SHA256 signature verification.

## Project structure

- `ecom`: Spring Boot backend (Java 17)
- `ecom-frontend`: Vite + React frontend

## Configuration

All secrets and environment-specific values are read from environment
variables (see `ecom/src/main/resources/application.properties` for the
variable names: database, Cloudinary, JWT, and Razorpay). Create a local
`ecom/.env` from your own values; `.env` files are gitignored and must
never be committed.

> **Security notice:** an earlier commit of this repository contained
> real `.env` files. They have been removed from the current tree, but
> removing a file does not erase it from git history or from copies
> anyone already made. The owner must rotate every credential that was
> in those files (database, Cloudinary, JWT signing secret, and
> Razorpay keys) and treat the old values as compromised.

## Notes

- Public registration always creates a `USER` account; it cannot grant
  an admin role.
- Password hashes are never serialized in API responses.
- There is no live deployment right now. The frontend calls
  `http://localhost:8080` unless `VITE_API_URL` is set, so run the
  backend locally first.
- Automated tests are minimal at the moment; most checking so far has
  been manual, through the UI and API calls.
