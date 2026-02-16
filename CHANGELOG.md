# Changelog

All notable changes to the Acme Product Platform will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Real-time WebSocket notifications for order updates

### Changed
- Improved search performance with Elasticsearch indexing

### Fixed
- Resolved race condition in payment processing

---

## [2.1.0] - 2026-02-15

### Added
- **Product Search**: Full-text search with Elasticsearch integration (#234)
  - Advanced filters for category, price range, and availability
  - Search suggestions and autocomplete
  - Relevance scoring for better results
- **Real-time Inventory**: WebSocket-based inventory updates (#245)
  - Live stock level updates
  - Low stock alerts
  - Out-of-stock notifications
- **Analytics Dashboard**: New analytics module (#256)
  - Revenue tracking
  - Customer behavior insights
  - Product performance metrics
- **API Rate Limiting**: Implemented rate limiting for API endpoints (#267)
- **Health Check Endpoints**: Added comprehensive health check system (#278)

### Changed
- **Performance**: Improved API response times by 40% (#289)
  - Optimized database queries
  - Implemented Redis caching layer
  - Added CDN for static assets
- **UI Redesign**: Updated design system with new components (#301)
  - New color palette
  - Improved accessibility (WCAG AA compliant)
  - Responsive design enhancements
- **Authentication**: Migrated to OAuth 2.0 with JWT (#312)
  - Added refresh token support
  - Improved session management
  - Multi-factor authentication support

### Fixed
- **Payment Processing**: Resolved payment gateway timeout issues (#323)
- **Auth Tokens**: Fixed token expiry bug causing premature logouts (#334)
- **Product Images**: Fixed image upload size validation (#345)
- **Email Notifications**: Resolved email queue backup issue (#356)
- **Mobile UI**: Fixed responsive layout issues on iOS devices (#367)

### Security
- **XSS Vulnerability**: Patched XSS vulnerability in product descriptions (#378)
- **Dependency Updates**: Updated dependencies with security patches (#389)
  - Updated Express to 4.18.2
  - Updated React to 18.2.0
  - Updated PostgreSQL driver to 8.11.0
- **SQL Injection**: Fixed SQL injection vulnerability in search (#401)

### Deprecated
- Legacy authentication API (v1) - will be removed in v3.0.0
- XML response format - use JSON instead

---

## [2.0.0] - 2026-01-10

### Added
- **Multi-tenant Support**: Full multi-tenant architecture (#156)
- **Advanced Permissions**: Role-based access control (RBAC) (#167)
- **Audit Logging**: Comprehensive audit trail for all operations (#178)
- **Export Functionality**: Data export in CSV and Excel formats (#189)
- **Webhook Support**: Configurable webhooks for events (#201)
- **API v2**: New REST API with improved design (#212)
  - OpenAPI 3.0 documentation
  - Pagination support
  - Filtering and sorting
  - Field selection

### Changed
- **Database Migration**: Migrated from MySQL to PostgreSQL (#223)
  - Breaking change: Database connection strings updated
  - Migration scripts provided
- **File Storage**: Moved to S3 from local file system (#234)
  - Breaking change: File URLs updated
  - Automatic migration tool provided
- **Node.js Version**: Upgraded to Node.js 20 LTS (#245)

### Removed
- **Legacy API**: Removed deprecated v1 API endpoints (#256)
- **Flash Support**: Removed Flash-based uploader (#267)

### Breaking Changes
- Database connection configuration format changed
- File storage URLs now use S3 format
- API v1 completely removed
- Authentication tokens format changed
- Minimum Node.js version now 20.0.0

### Migration Guide
See [MIGRATION_v2.md](docs/MIGRATION_v2.md) for detailed migration instructions.

---

## [1.9.2] - 2025-12-20

### Fixed
- **Critical**: Fixed data loss bug in batch operations (#145)
- **Critical**: Resolved memory leak in WebSocket connections (#146)
- **High**: Fixed incorrect tax calculations for international orders (#147)

### Security
- **Critical**: Patched authentication bypass vulnerability (#148)
- Updated all dependencies to latest secure versions

---

## [1.9.1] - 2025-12-05

### Fixed
- Fixed cart total calculation rounding error (#134)
- Resolved issue with PDF generation for invoices (#135)
- Fixed broken links in email templates (#136)

### Changed
- Improved error messages for validation failures (#137)

---

## [1.9.0] - 2025-11-15

### Added
- **Customer Portal**: Self-service customer portal (#101)
  - Order history
  - Account management
  - Address book
  - Payment methods
- **Gift Cards**: Gift card support (#112)
- **Wishlists**: Customer wishlist functionality (#123)

### Changed
- Improved checkout flow UX (#124)
- Enhanced product filtering interface (#125)

### Fixed
- Fixed discount code validation logic (#126)
- Resolved issue with bulk product import (#127)

---

## [1.8.0] - 2025-10-01

### Added
- **Mobile App API**: REST API endpoints for mobile apps (#78)
- **Push Notifications**: Firebase Cloud Messaging integration (#89)
- **Product Reviews**: Customer product review system (#91)
- **Social Login**: OAuth login with Google and Facebook (#92)

### Changed
- Improved product catalog load time by 50% (#93)
- Updated UI framework to latest version (#94)

### Fixed
- Fixed memory leak in image processing (#95)
- Resolved timezone issues in order timestamps (#96)

---

## [1.7.0] - 2025-09-01

### Added
- **Inventory Management**: Advanced inventory tracking (#67)
- **Supplier Integration**: API for supplier systems (#68)
- **Barcode Scanning**: Support for barcode scanning (#69)

### Changed
- Refactored order processing pipeline (#70)
- Improved database query performance (#71)

---

## [1.6.0] - 2025-08-01

### Added
- **Multi-currency Support**: Support for multiple currencies (#56)
- **Tax Engine**: Automated tax calculation system (#57)
- **Shipping Integration**: Integration with major shipping providers (#58)

### Changed
- Updated payment gateway integration (#59)
- Improved admin dashboard UX (#60)

---

## [1.5.0] - 2025-07-01

### Added
- **Order Tracking**: Real-time order tracking for customers (#45)
- **Email Notifications**: Automated email notification system (#46)
- **Product Variants**: Support for product variants (size, color, etc.) (#47)

### Changed
- Redesigned product detail page (#48)
- Optimized image loading (#49)

---

## [1.0.0] - 2025-06-01

### Added
- Initial release of Acme Product Platform
- Product catalog management
- Shopping cart functionality
- Order processing
- Customer management
- Basic reporting
- Admin dashboard
- RESTful API
- User authentication
- Payment integration (Stripe)

---

## Legend

- **Added**: New features
- **Changed**: Changes to existing functionality
- **Deprecated**: Features that will be removed in future versions
- **Removed**: Features that have been removed
- **Fixed**: Bug fixes
- **Security**: Security-related changes

## Issue Severity

- **Critical**: System down, data loss, security breach
- **High**: Major feature broken, significant impact
- **Medium**: Feature partially broken, moderate impact
- **Low**: Minor issue, cosmetic, workaround available

---

For more details on any release, see the [GitHub Releases](https://github.com/acme/product-platform/releases) page.

[Unreleased]: https://github.com/acme/product-platform/compare/v2.1.0...HEAD
[2.1.0]: https://github.com/acme/product-platform/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/acme/product-platform/compare/v1.9.2...v2.0.0
[1.9.2]: https://github.com/acme/product-platform/compare/v1.9.1...v1.9.2
[1.9.1]: https://github.com/acme/product-platform/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/acme/product-platform/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/acme/product-platform/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/acme/product-platform/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/acme/product-platform/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/acme/product-platform/compare/v1.0.0...v1.5.0
[1.0.0]: https://github.com/acme/product-platform/releases/tag/v1.0.0
