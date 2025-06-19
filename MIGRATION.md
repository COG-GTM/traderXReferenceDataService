# Migration Guide: Reference Data Service

This document outlines the changes required in dependent services when migrating from the monorepo reference-data service to the standalone Reference Data Service.

## Overview

The reference-data service has been extracted from the TraderX monorepo into a standalone microservice. This requires updating configuration in services that depend on the reference data API.

## Dependent Services

### 1. Trade Service

**Location**: `trade-service/` in the original monorepo

**Required Changes**:
- Update the `REFERENCE_DATA_HOST` environment variable
- Ensure network connectivity to the new service location

**Configuration Update**:
```yaml
# In docker-compose.yml or deployment configuration
environment:
  - REFERENCE_DATA_HOST=<new-reference-data-service-host>
```

**Original Configuration** (in monorepo):
```yaml
environment:
  - REFERENCE_DATA_HOST=reference-data  # Docker service name
```

**New Configuration** (standalone):
```yaml
environment:
  - REFERENCE_DATA_HOST=reference-data-service.example.com  # External host
  # OR for local development:
  - REFERENCE_DATA_HOST=localhost  # If running locally
```

### 2. Web Front-End (Angular)

**Location**: `web-front-end/angular/` in the original monorepo

**Required Changes**:
- Update reference data URL in environment configuration files
- Ensure CORS configuration allows requests from the frontend domain

**Files to Update**:
- `main/environments/environment.ts`
- `main/environments/environment.local.ts` 
- `main/environments/environment.prod.ts`

**Configuration Update**:
```typescript
// Before (monorepo)
export const environment = {
  refrenceDataUrl: `//${window.location.hostname}:18085`,
  // ... other config
};

// After (standalone service)
export const environment = {
  refrenceDataUrl: 'https://reference-data-service.example.com',
  // OR for local development:
  refrenceDataUrl: 'http://localhost:18085',
  // ... other config
};
```

### 3. Ingress/API Gateway Configuration

**Location**: `ingress/` and `gitops/base/ingress/` in the original monorepo

**Required Changes**:
- Update routing rules for `/reference-data` paths
- Configure upstream service location

**Original Configuration**:
```yaml
# ingress/nginx.traderx.conf.template
location /reference-data/ {
    proxy_pass http://reference-data:18085/;
}
```

**New Configuration**:
```yaml
# Update to point to standalone service
location /reference-data/ {
    proxy_pass http://reference-data-service.example.com:18085/;
}
```

## Network and Security Considerations

### 1. Network Connectivity
- Ensure dependent services can reach the new reference data service
- Configure appropriate firewall rules and security groups
- Consider service mesh or API gateway for internal communication

### 2. Service Discovery
- Update service discovery configuration if using tools like Consul, Eureka, etc.
- Configure DNS entries for the new service location
- Update load balancer configurations

### 3. CORS Configuration
The standalone reference data service enables CORS by default:
```typescript
// In main.ts
const app = await NestFactory.create(AppModule, { cors: true });
```

If you need to restrict CORS origins:
```typescript
const app = await NestFactory.create(AppModule, {
  cors: {
    origin: ['https://your-frontend-domain.com'],
    credentials: true,
  }
});
```

## Deployment Strategies

### 1. Blue-Green Deployment
1. Deploy the standalone reference data service alongside the monorepo
2. Update dependent services to point to the new service
3. Verify functionality with the new service
4. Remove the reference data service from the monorepo

### 2. Gradual Migration
1. Deploy standalone service
2. Update one dependent service at a time
3. Monitor and verify each migration step
4. Complete migration once all services are updated

### 3. Feature Flag Approach
1. Add configuration flags to dependent services
2. Deploy standalone service
3. Use feature flags to gradually switch traffic
4. Remove flags once migration is complete

## Testing Migration

### 1. API Compatibility Testing
Verify that the standalone service provides the same API responses:

```bash
# Test all stocks endpoint
curl http://localhost:18085/stocks

# Test specific stock lookup
curl http://localhost:18085/stocks/AAPL

# Compare responses with original service
```

### 2. Integration Testing
- Test dependent services with the new reference data service
- Verify trade validation still works in Trade Service
- Confirm security lookup works in Web Front-End

### 3. Performance Testing
- Compare response times between monorepo and standalone service
- Test under expected load conditions
- Monitor resource usage

## Rollback Plan

If issues arise during migration:

### 1. Immediate Rollback
- Revert environment variable changes in dependent services
- Point back to monorepo reference data service
- Monitor for service recovery

### 2. Configuration Rollback
```bash
# Revert Trade Service configuration
REFERENCE_DATA_HOST=reference-data  # Back to monorepo service name

# Revert Web Front-End configuration
refrenceDataUrl: `//${window.location.hostname}:18085`  # Back to local port
```

## Monitoring and Observability

### 1. Health Checks
The standalone service provides health check endpoints:
```bash
curl http://reference-data-service:18085/health
```

### 2. Logging
- Monitor application logs for errors
- Set up centralized logging if not already configured
- Track API request patterns and errors

### 3. Metrics
- Monitor response times and throughput
- Track error rates and availability
- Set up alerts for service degradation

## Support and Troubleshooting

### Common Issues

1. **Connection Refused**
   - Verify service is running and accessible
   - Check network connectivity and firewall rules
   - Confirm correct host and port configuration

2. **CORS Errors**
   - Verify CORS configuration in the service
   - Check browser developer tools for specific CORS errors
   - Ensure frontend domain is allowed

3. **Data Loading Issues**
   - Verify CSV file is accessible in the container
   - Check file permissions and path configuration
   - Monitor service startup logs

### Getting Help
- Check service logs: `docker-compose logs reference-data`
- Verify API endpoints: `curl http://localhost:18085/stocks`
- Review configuration files and environment variables
