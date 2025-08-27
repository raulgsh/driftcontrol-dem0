# DriftControl Test Execution Checklist

## 📋 Pre-Test Setup

- [ ] Repository is on clean main branch
- [ ] DriftControl GitHub Action is properly configured
- [ ] All test files are committed to main branch
- [ ] GitHub token permissions are configured (`contents: read`, `pull-requests: write`)

## 🔴 High Severity Tests (Should Block Merge)

### API Drift Tests
- [ ] **Breaking Parameter Change**: Path parameter `userId` → `userIdentifier` (✅ Already implemented)
- [ ] **Endpoint Removal**: Remove existing API endpoint
- [ ] **Required Field Removal**: Remove required field from request/response schema
- [ ] **Response Schema Breaking**: Remove required response fields

### Database Drift Tests  
- [ ] **Column Deletion**: `DROP COLUMN email` (✅ Already implemented in 002_drop_email_column.sql)
- [ ] **Table Deletion**: `DROP TABLE user_profiles` (✅ Already implemented in 005_high_risk_destructive.sql)
- [ ] **Constraint Removal**: Drop foreign key constraints
- [ ] **Data Type Narrowing**: Change column type causing data loss

### Dependency Drift Tests
- [ ] **Major Version Bump**: Upgrade to breaking version (express 4.x → 5.x)
- [ ] **Malicious Package**: Add `event-stream` or `flatmap-stream` (✅ Already in package-lock.json)
- [ ] **Security Vulnerability**: Add package with known CVE
- [ ] **Integrity Mismatch**: Corrupted package hash (✅ Already implemented)

### Infrastructure Drift Tests
- [ ] **Security Group Deletion**: Remove SSH/database access rules (✅ Already in terraform/plan.json)
- [ ] **Resource Deletion**: Delete database or storage resources
- [ ] **Public Access**: Change S3 bucket to public access (✅ Already in terraform/plan.json)
- [ ] **Critical Service Removal**: Remove essential infrastructure components

### Configuration Drift Tests
- [ ] **Secret Key Changes**: Modify JWT secrets or API keys
- [ ] **Database Connection**: Change database connection strings
- [ ] **Auth Provider Changes**: Modify OAuth configurations
- [ ] **Service Endpoint Changes**: Update critical service endpoints

## 🟡 Medium Severity Tests (Configurable Blocking)

### API Drift Tests
- [ ] **Required Field Addition**: Add required field to existing endpoint
- [ ] **Type Changes**: Change parameter types (string → integer)
- [ ] **Authentication Requirements**: Add auth to previously open endpoint
- [ ] **Rate Limiting**: Change rate limiting policies

### Database Drift Tests
- [ ] **NOT NULL Constraints**: Add NOT NULL to existing columns (✅ Already in 003_medium_risk_changes.sql)
- [ ] **UNIQUE Constraints**: Add unique constraints (✅ Already in 003_medium_risk_changes.sql)
- [ ] **Type Narrowing**: VARCHAR length reductions (✅ Already in 003_medium_risk_changes.sql)
- [ ] **Foreign Key Addition**: Add foreign key constraints (✅ Already in 003_medium_risk_changes.sql)

### Dependency Drift Tests
- [ ] **Minor Version Bumps**: Minor version updates with potential breaking changes
- [ ] **License Changes**: MIT → GPL license modifications
- [ ] **New Dependencies**: Add dependencies with known issues
- [ ] **Transitive Dependencies**: Security issues in sub-dependencies

### Infrastructure Drift Tests
- [ ] **Instance Size Changes**: Scale up/down instance types (✅ Already in terraform/plan.json)
- [ ] **Cost Increases**: Changes exceeding cost thresholds
- [ ] **Security Policy Changes**: Modify but don't remove security policies
- [ ] **Network Configuration**: Subnet or VPC modifications

### Configuration Drift Tests
- [ ] **Feature Flag Changes**: Toggle critical feature flags
- [ ] **Service Dependencies**: Modify service discovery configuration
- [ ] **Environment Variables**: Add/remove non-critical environment variables
- [ ] **Container Configuration**: Docker service modifications

## 🟢 Low Severity Tests (Informational Only)

### API Drift Tests
- [ ] **New Endpoints**: Add new API endpoints (✅ Already implemented)
- [ ] **Optional Parameters**: Add optional query parameters (✅ Already implemented)
- [ ] **Documentation Updates**: API description changes
- [ ] **Response Field Addition**: Add optional response fields

### Database Drift Tests
- [ ] **New Tables**: Create new tables (✅ Already in 004_low_risk_additions.sql)
- [ ] **Optional Columns**: Add nullable columns (✅ Already in 004_low_risk_additions.sql)
- [ ] **Index Addition**: Performance indexes (✅ Already in 004_low_risk_additions.sql)
- [ ] **Function/Trigger Addition**: Add stored procedures (✅ Already in 004_low_risk_additions.sql)

### Dependency Drift Tests
- [ ] **Patch Updates**: Patch version updates (security fixes)
- [ ] **Dev Dependencies**: Development-only dependency changes
- [ ] **Build Tools**: Webpack, Babel configuration updates
- [ ] **Optional Dependencies**: Add optional/peer dependencies

### Infrastructure Drift Tests
- [ ] **Tag Changes**: Resource tagging updates
- [ ] **Metadata Updates**: Description and metadata changes
- [ ] **Monitoring**: Add monitoring/logging resources
- [ ] **Documentation**: Infrastructure documentation updates

### Configuration Drift Tests
- [ ] **Optional Settings**: Add optional configuration keys
- [ ] **Default Values**: Change default configuration values
- [ ] **Logging Levels**: Modify logging verbosity
- [ ] **Non-Critical Flags**: Toggle non-essential feature flags

## 🔗 Cross-Layer Correlation Tests

### API + Database Correlations
- [ ] **Related Schema Changes**: API field addition + corresponding DB column
- [ ] **Endpoint + Migration**: New API endpoint + supporting database changes
- [ ] **Parameter Rename**: API parameter + database column rename correlation

### Infrastructure + Configuration Correlations
- [ ] **Database Changes**: Infrastructure DB changes + app config updates
- [ ] **Service Addition**: New infrastructure service + configuration addition
- [ ] **Network Changes**: VPC changes + service discovery config updates

### Dependency + API Correlations
- [ ] **Framework Updates**: Framework upgrade + API behavior changes
- [ ] **Security Patches**: Security update + API policy changes
- [ ] **Library Changes**: Library update + endpoint modifications

## 🧪 Advanced Feature Tests

### Override and Emergency Features
- [ ] **Override Functionality**: Test emergency bypass with `override: 'true'`
- [ ] **Audit Trail**: Verify override creates audit record
- [ ] **Cost Threshold**: Test infrastructure cost blocking
- [ ] **Custom Risk Policies**: Test environment-specific blocking rules

### Performance and Edge Cases
- [ ] **Large Changes**: Multiple files with many modifications
- [ ] **Binary Files**: Test handling of binary file changes
- [ ] **Rename Detection**: File/resource rename identification
- [ ] **Concurrent Changes**: Multiple PR scenarios

### LLM Integration Tests (If Configured)
- [ ] **Plain English Explanations**: Enhanced explanations with LLM
- [ ] **Context-Aware Analysis**: LLM understanding of change context
- [ ] **Business Impact**: Business-focused impact analysis
- [ ] **Fallback Behavior**: Graceful degradation when LLM unavailable

## 📊 Validation Criteria

For each test, verify:

- [ ] **Detection**: Change was properly identified
- [ ] **Classification**: Correct risk level assigned
- [ ] **Blocking**: Merge blocking behavior matches configuration
- [ ] **Explanation**: Clear, actionable feedback provided
- [ ] **Performance**: Analysis completed within time limits
- [ ] **Correlation**: Related changes properly linked (if applicable)

## 🎯 Test Execution Strategy

### Phase 1: Individual Risk Level Testing
1. Create separate branches for each risk level
2. Make one type of change per branch
3. Create PR and observe DriftControl analysis
4. Document results and behavior

### Phase 2: Mixed Severity Testing
1. Combine changes of different risk levels
2. Verify highest severity determines blocking
3. Confirm all changes are reported
4. Test priority and aggregation logic

### Phase 3: Cross-Layer Testing
1. Make related changes across multiple files
2. Verify correlation detection
3. Test confidence scoring
4. Validate relationship explanations

### Phase 4: Stress Testing
1. Large-scale multi-file changes
2. Performance under load
3. Edge case scenarios
4. Error handling validation

## ✅ Success Criteria

- **Detection Rate**: 100% of intended changes detected
- **Classification Accuracy**: >95% correct risk level assignment
- **False Positive Rate**: <5% incorrect classifications
- **Performance**: All analyses complete within 2-minute GitHub Action timeout
- **Blocking Behavior**: Correct merge blocking based on configuration
- **User Experience**: Clear, actionable feedback for all detected changes

## 📝 Documentation Requirements

For each test execution:

- [ ] Screenshot of DriftControl PR comment
- [ ] GitHub Action log output
- [ ] Performance metrics (execution time)
- [ ] Any unexpected behavior or false positives/negatives
- [ ] Recommendations for improvement

This checklist ensures comprehensive coverage of all DriftControl features and capabilities across all supported drift detection scenarios.