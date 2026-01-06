# Contributing to ID Broker

Thank you for your interest in contributing to ID Broker! This guide will help you get started with building, testing, and developing the project.

## Building and Running

### Prerequisites

- Go 1.25.3 or later
- Access to a Cloud Foundry environment
- UAA client credentials with `uaa.admin` or appropriate user management scope
- CredHub access

### Build

```bash
# Set version information
export VERSION="1.0.0"
export COMMIT=$(git rev-parse --short HEAD)

# Build
./.github/scripts/build.sh

# Or manually
go build -ldflags "-X github.com/rabobank/id-broker/cfg.Version=${VERSION} \
                   -X github.com/rabobank/id-broker/cfg.CommitHash=${COMMIT} \
                   -X github.com/rabobank/id-broker/cfg.BuildTime=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
         -o id-broker
```

### Run Tests

```bash
# Run all tests
go test ./...

# Or use the script
./.github/scripts/runTests.sh

# Run specific package tests
go test ./controllers -v
```

### Deploy to Cloud Foundry

```bash
# Push the application
cf push id-broker -b binary_buildpack -c ./id-broker

# Set environment variables
cf set-env id-broker USERNAME broker-user
cf set-env id-broker PASSWORD broker-password
cf set-env id-broker UAA_CLIENT_ID id-broker-client
cf set-env id-broker UAA_CLIENT_SECRET client-secret

# Restage
cf restage id-broker

# Register as a service broker
cf create-service-broker id-broker broker-user broker-password https://id-broker.cf.example.com
cf enable-service-access cf.identity
```

## Development

### Code Style

- Follow standard Go conventions
- PascalCase for exported types and functions
- camelCase for private functions
- Group imports: standard library, third-party, local packages
- Always handle errors explicitly

### Running Locally

For local development, you'll need:
1. Access to a CF environment's UAA and CredHub
2. Valid UAA client credentials
3. CredHub connectivity

Set up environment variables and run:
```bash
export USERNAME=admin
export PASSWORD=secret
export UAA_CLIENT_ID=your-client
export UAA_CLIENT_SECRET=your-secret
export UAA_URL=https://uaa.cf.example.com
export CREDHUB_URL=https://credhub.cf.example.com:8844

go run main.go
```

## Troubleshooting

### Common Issues

**Problem**: "Unable to initialize credhub client"
- Ensure CREDHUB_URL is correct and accessible
- Verify UAA_CLIENT_ID has permissions to access CredHub
- Check network connectivity to CredHub

**Problem**: "failed to get token for instance"
- Verify the service instance exists and binding is valid
- Check that the application certificate is valid
- Ensure the app GUID matches the binding

**Problem**: "User has no permissions to manage requested service"
- User must be a space developer/manager for the space containing the service instance
- Or user must have `cloud_controller.admin` scope

## Contribution Guidelines

This project follows standard Go contribution guidelines:
1. Fork the repository
2. Create a feature branch
3. Make your changes with tests
4. Run `go test ./...` and `go vet ./...`
5. Submit a pull request

## License

See [LICENSE](LICENSE) file for details.
