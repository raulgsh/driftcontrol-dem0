# DriftControl Exhaustive Test Suite

This directory contains a comprehensive test suite designed to evaluate the exhaustiveness of DriftControl's drift detection capabilities across all supported change types and risk levels.

## 🎯 Test Objectives

The test suite aims to validate DriftControl's ability to:

1. **Detect All Risk Levels**: High, Medium, and Low severity changes
2. **Cover All Drift Types**: API, Database, Dependencies, Infrastructure, Configuration
3. **Identify Cross-Layer Correlations**: Changes that affect multiple components
4. **Provide Accurate Risk Assessment**: Proper classification and blocking behavior
5. **Generate Meaningful Feedback**: Clear explanations and recommendations

## 📁 Test Structure

### Core Test Files

| File | Purpose | Risk Scenarios |
|------|---------|----------------|
| `openapi.yaml` | API drift detection | Breaking changes, parameter modifications, schema updates |
| `package.json` + `package-lock.json` | Dependency drift | Version bumps, security vulnerabilities, license changes |
| `migrations/*.sql` | Database drift | DROP operations, constraints, schema changes |
| `terraform/` | Infrastructure drift | Resource deletions, security changes, cost increases |
| `config/*.yml` | Configuration drift | Secret changes, service modifications, feature flags |
| `docker-compose.yml` | Container drift | Service changes, environment modifications |
| `feature-flags.json` | Feature toggle drift | Flag state changes, rollout modifications |

### Test Scenario Categories

#### 🔴 High Severity (Should Block Merge)

**API Changes:**
- ✅ Required path parameter renamed (`userId` → `userIdentifier`)
- ✅ Endpoint removal or breaking changes
- ✅ Response schema field removal
- ✅ Required request field removal

**Database Changes:**
- ✅ `DROP COLUMN email` (data loss)
- ✅ `DROP TABLE user_profiles` (complete data loss)
- ✅ Destructive type changes causing truncation
- ✅ Table/column renames breaking application references

**Dependencies:**
- ✅ Major version bumps (`express 4.x → 5.x`)
- ✅ Known malicious packages (`event-stream`, `flatmap-stream`)
- ✅ Security vulnerabilities (`eslint-scope@3.7.2`)
- ✅ Package integrity mismatches (corrupted hash)

**Infrastructure:**
- ✅ Security group deletions (SSH/DB access removal)
- ✅ Database instance deletion
- ✅ S3 bucket public access policy changes
- ✅ Critical resource deletions

**Configuration:**
- ✅ Secret key additions/removals
- ✅ Database connection string changes
- ✅ Authentication provider modifications
- ✅ Critical service endpoint changes

#### 🟡 Medium Severity (Configurable Blocking)

**API Changes:**
- ✅ Required field additions to existing endpoints
- ✅ Parameter type changes (`string` → `integer`)
- ✅ Response schema structure modifications
- ✅ Authentication requirement additions

**Database Changes:**
- ✅ `NOT NULL` constraint additions
- ✅ `UNIQUE` constraint additions
- ✅ Column type narrowing (`TEXT` → `VARCHAR(50)`)
- ✅ Foreign key constraint additions

**Dependencies:**
- ✅ Minor version bumps with potential breaking changes
- ✅ License changes (MIT → GPL)
- ✅ Transitive dependency security issues
- ✅ New dependency additions with known issues

**Infrastructure:**
- ✅ Instance size changes (`t3.micro` → `t3.large`)
- ✅ Cost threshold breaches (>$100/month increase)
- ✅ Security group rule modifications
- ✅ Network configuration changes

**Configuration:**
- ✅ Feature flag state changes
- ✅ Service dependency modifications
- ✅ Environment variable additions/removals
- ✅ Docker container configuration changes

#### 🟢 Low Severity (Informational Only)

**API Changes:**
- ✅ New endpoint additions
- ✅ Optional parameter additions
- ✅ Documentation updates
- ✅ Response field additions (non-breaking)

**Database Changes:**
- ✅ New table creation
- ✅ Optional column additions
- ✅ Index additions for performance
- ✅ Trigger/function additions

**Dependencies:**
- ✅ Patch version updates
- ✅ New optional dependency additions
- ✅ Development dependency changes
- ✅ Build tool updates

**Infrastructure:**
- ✅ Tag changes/additions
- ✅ Metadata updates
- ✅ Non-critical resource additions
- ✅ Monitoring configuration additions

**Configuration:**
- ✅ Optional configuration key additions
- ✅ Default value changes
- ✅ Non-critical feature flag changes
- ✅ Logging level modifications

## 🔗 Cross-Layer Correlation Tests

The test suite includes scenarios that test DriftControl's ability to identify relationships between changes across different layers:

### API + Database Correlations
- API endpoint changes + corresponding database schema changes
- New API fields + new database columns
- API parameter renames + database column renames

### Infrastructure + Configuration Correlations  
- Database infrastructure changes + application database config updates
- Service additions + corresponding configuration additions
- Network changes + service discovery configuration updates

### Dependency + API Correlations
- Library upgrades + API version changes
- Security patches + API security policy updates
- Framework updates + endpoint behavior modifications

## 🧪 Testing Methodology

### Phase 1: Individual Risk Level Validation
1. Make isolated changes of each risk level
2. Verify DriftControl correctly identifies severity
3. Confirm blocking behavior matches configuration
4. Validate explanation quality and accuracy

### Phase 2: Multi-Change Scenarios
1. Combine changes across different risk levels
2. Test mixed severity scenarios
3. Validate highest severity determines blocking
4. Confirm all changes are properly reported

### Phase 3: Cross-Layer Correlation Testing
1. Make related changes across multiple files
2. Verify correlation detection accuracy
3. Test root cause identification
4. Validate relationship confidence scores

### Phase 4: Advanced Feature Testing
1. Test override functionality with audit trail
2. Validate cost threshold enforcement
3. Test LLM integration (if configured)
4. Verify rename detection capabilities

### Phase 5: Edge Case and Stress Testing
1. Large-scale changes (multiple files/many changes)
2. Complex nested configuration changes
3. Binary file handling
4. Performance under load

## 📊 Expected Results

### Risk Classification Accuracy
- **High Severity**: 100% blocking (unless overridden)
- **Medium Severity**: Configurable blocking based on `fail_on_medium`
- **Low Severity**: Informational comments only

### Correlation Detection
- **API-Database**: 85%+ confidence for related changes
- **Infrastructure-Config**: 90%+ confidence for service changes
- **Cross-layer**: 70%+ confidence for complex relationships

### Performance Benchmarks
- **Total Scan Time**: <60 seconds for full test suite
- **Individual File Analysis**: <5 seconds per file
- **Cross-correlation Analysis**: <10 seconds for relationship detection

## 🚨 Known Test Scenarios

### Security-Critical Tests
- Secret exposure detection
- Database credential changes
- API authentication bypass scenarios
- Infrastructure security policy removals

### Data Loss Prevention Tests
- Column/table deletion detection
- Irreversible schema changes
- Data migration requirement identification
- Backup verification prompts

### Compliance Testing
- License change detection
- Data export requirement changes
- Privacy policy modifications
- Regulatory compliance impacts

## 📝 Test Execution Instructions

1. **Initial Baseline**: Start with clean main branch
2. **Incremental Testing**: Make changes one category at a time
3. **Validation**: Create PRs to trigger DriftControl analysis
4. **Documentation**: Record results for each scenario
5. **Iteration**: Refine test cases based on findings

## 🔍 Analysis Criteria

For each test scenario, evaluate:

1. **Detection Accuracy**: Was the change properly identified?
2. **Risk Assessment**: Is the severity classification correct?
3. **Explanation Quality**: Are the explanations clear and actionable?
4. **Blocking Behavior**: Does the merge blocking work as expected?
5. **Performance**: Are response times within acceptable limits?

## 📈 Success Metrics

- **Coverage**: 100% of documented drift types detected
- **Accuracy**: >95% correct risk level classification
- **False Positives**: <5% of changes incorrectly flagged
- **False Negatives**: <1% of high-risk changes missed
- **Performance**: All scans complete within 2-minute timeout

This comprehensive test suite provides a thorough evaluation framework for DriftControl's capabilities across all supported drift detection scenarios.