# Buzzin Online Shopping

An e-commerce application with a Spring Boot backend and a React
frontend. The backend uses PostgreSQL (not MySQL), Spring Security with
JWT and BCrypt, Cloudinary for product images, and Razorpay for payments
with server-side order totals and HMAC-SHA256 signature verification.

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
> in those files — database, Cloudinary, JWT signing secret, and
> Razorpay keys — and treat the old values as compromised.

## Notes

- Public registration always creates a `USER` account; it cannot grant
  an admin role.
- Password hashes are never serialized in API responses.
