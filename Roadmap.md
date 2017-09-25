This is the official roadmap for the Monocular project. This project is currently in beta, and this roadmap illustrates our plan to get to a stable release. It may change between now and then.

## Beta releases (0.x)
### 0.2.1 [[Released](https://github.com/helm/monocular/releases/tag/v0.2.1)]
- Remove same-domain requirement, allow specifying backend address
- Fix URL link for deployments

### 0.3.0 [[Released](https://github.com/helm/monocular/releases/tag/v0.3.0)]
- Support Chart `appVersion` field
- Link to GitHub profiles for stable and incubator repositories
- Hide Charts marked as deprecated
- Chart list view and deployments view design rehaul

### 0.4.0 [[Released](https://github.com/helm/monocular/releases/tag/v0.4.0)]
- Add custom repositories from UI/API
- Redis backend for cache
- Version number shown in homepage
- Ability to specify a namespace other than default when installing a chart

### 0.5.0
- Authentication with Monocular using OAuth providers (GitHub, Facebook, Twitter, Google...)
- New database backend for persisting user data and sessions
- Star/rate and review charts

### 0.6.0
- Improve repository indexing and caching - move to background workers
- Manually refresh charts from Repositories page
- Refresh repository when added

## Stable releases (1.x)
## 1.0.0
- Support self-signed certificates for internal repositories
- Authentication and Authorization
- Star/rate and review Charts
- Configure values on install
- Support upgrading Helm releases
- Improve repository indexing and caching
- Allow base href for UI to be configurable