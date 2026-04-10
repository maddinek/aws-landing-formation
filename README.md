# aws-landing-formation

**Infrastructure as Code for AWS Organizations and Landing Zones** — a maintained continuation of [org-formation-cli](https://github.com/org-formation/org-formation-cli).

> This project builds on the excellent work of Olaf Conijn and the org-formation community. The original project is in low-maintenance mode (last release: April 2024, 86 open issues), while AWS has shipped significant new Organizations features. This fork aims to modernize the tooling and close the gap.

## Why This Fork?

AWS Organizations has evolved substantially since org-formation's last release. Several new policy types, enforcement mechanisms, and organizational controls have been introduced — none of which are supported by the original CLI. At the same time, the dependency stack has aged and the project's maintenance cadence has slowed.

This fork provides:

- Support for **new AWS Organizations policy types** (RCPs, Declarative Policies, and more)
- **Modernized dependencies** (TypeScript 5.x, latest AWS SDK v3, etc.)
- **Active maintenance** with regular releases
- Full **backwards compatibility** with existing org-formation templates

---

## Installation

```bash
npm install -g aws-landing-formation
```

CLI commands available after install:

```bash
aws-landing-formation <command>   # full name
alf <command>                     # shorthand
org-formation <command>           # backwards-compatible alias
ofn <command>                     # backwards-compatible alias
```

Or use via npx:

```bash
npx aws-landing-formation init organization.yml --region us-east-1
npx aws-landing-formation update organization.yml
npx aws-landing-formation perform-tasks tasks.yml
```

---

## Compatibility

This project maintains full backwards compatibility with existing org-formation templates. The `OC::ORG::*` resource type namespace and all CLI commands remain unchanged. Existing `organization.yml` files work without modification.

If you are migrating from `aws-organization-formation`, the only change is the package name. All template syntax, commands, and behavior are identical — plus you get the new features below.

---

## Roadmap

### Phase 1: Resource Control Policies (RCPs)

**Priority: High** | [Original issue: org-formation-cli#601](https://github.com/org-formation/org-formation-cli/issues/601)

Resource Control Policies were launched **November 2024**. They are the resource-centric complement to SCPs:

- **SCPs** restrict what *principals* (users/roles) can do
- **RCPs** restrict what can be done *to resources* — including by external principals

RCPs use the same Organizations API as SCPs (`CreatePolicy`, `AttachPolicy`, etc.) with `Type: RESOURCE_CONTROL_POLICY`. At launch, RCPs support S3, STS, KMS, SQS, Secrets Manager, ECR, and OpenSearch Serverless.

#### Implementation plan

The existing SCP implementation serves as the direct template. Changes needed:

| Layer | File(s) | What to do |
|-------|---------|------------|
| Resource type enum | `src/parser/model/resource-types.ts` | Add `ResourceControlPolicy = 'OC::ORG::ResourceControlPolicy'` |
| Resource model | `src/parser/model/` | New `resource-control-policy-resource.ts` (mirrors `service-control-policy-resource.ts`) |
| Parser registration | `src/parser/model/index.ts`, `resources-section.ts` | Register the new resource type |
| AWS reader | `src/aws-provider/aws-organization-reader.ts` | Read RCPs via `listPolicies({ Filter: 'RESOURCE_CONTROL_POLICY' })` |
| AWS writer | `src/aws-provider/aws-organization-writer.ts` | Create/update/delete/attach/detach RCPs |
| Org binder | `src/org-binder/org-binder.ts`, `org-tasks-provider.ts` | Bind RCP resources to targets (root, OUs, accounts) |
| Tests | `test/unit-test/parser/`, `test/unit-test/org-binder/` | Unit tests mirroring SCP test coverage |
| Docs | `docs/` | Document `OC::ORG::ResourceControlPolicy` syntax |

#### Example template syntax

```yaml
Organization:
  ResourceControlPolicies:
    RestrictS3ExternalAccess:
      Type: OC::ORG::ResourceControlPolicy
      Properties:
        PolicyName: restrict-s3-external-access
        Description: Prevent external access to S3 buckets
        PolicyDocument:
          Version: '2012-10-17'
          Statement:
            - Effect: Deny
              Principal: '*'
              Action: 's3:*'
              Resource: '*'
              Condition:
                StringNotEquals:
                  aws:PrincipalOrgID: !Ref Organization
```

---

### Phase 2: Declarative Policies

**Priority: High** | Launched **December 2024**

Declarative Policies enforce service configurations at the platform level. Unlike SCPs/RCPs (which deny API calls), declarative policies enforce a desired *state* that persists even as AWS adds new APIs.

Current API type: `DECLARATIVE_POLICY_EC2` — supports EC2, VPC, and EBS controls:

- Enforce IMDSv2
- Block public access for EBS snapshots, EC2 AMIs, VPC
- Restrict allowed AMI settings
- Control serial console access

#### Implementation plan

New resource type: `OC::ORG::DeclarativePolicy`

Follows the same pattern as RCP implementation, with the addition of a `PolicyType` property to distinguish between declarative policy subtypes (currently only EC2, but more expected from AWS).

---

### Phase 3: Additional Policy Types

**Priority: Medium** | Various launch dates (2019-2025)

AWS has added several policy types to Organizations over the years. These all use the same API surface and can be implemented incrementally:

| Policy Type | API Type Value | Launched | Notes |
|-------------|---------------|----------|-------|
| Tag Policy | `TAG_POLICY` | Nov 2019 | Standardize tag usage across accounts |
| Backup Policy | `BACKUP_POLICY` | Jun 2020 | Centralized backup plans |
| AI Services Opt-Out | `AISERVICES_OPT_OUT_POLICY` | Jul 2020 | Opt out of AI service data usage |
| Chatbot Policy | `CHATBOT_POLICY` | Oct 2024 | AWS Chatbot controls |
| SecurityHub Policy | `SECURITYHUB_POLICY` | 2025 | Centralized SecurityHub config |
| Inspector Policy | `INSPECTOR_POLICY` | Nov 2025 | Centralized Inspector config |
| S3 Policy | `S3_POLICY` | Nov 2025 | S3 service-level controls |
| Bedrock Policy | `BEDROCK_POLICY` | 2025 | Bedrock guardrails |

**Approach:** Implement a generic `OC::ORG::Policy` resource type that accepts a `PolicyType` property, reducing the need for per-type boilerplate. The existing SCP and RCP types remain as-is for backwards compatibility and ergonomics.

---

### Phase 4: Dependency Modernization

**Priority: Medium**

| Dependency | Current | Target | Impact |
|------------|---------|--------|--------|
| TypeScript | ~4.4 | 5.x | Modern language features, better performance |
| commander | ^2.20 | 12.x+ | Modern CLI framework features |
| archiver | ^5.3 | 7.x | Security patches, ESM support |
| uuid | ^8.3 | 11.x+ | Smaller, faster |
| node-fetch | ^2.6 | Remove (use native fetch) | Node 18+ has built-in fetch |
| eslint | ^6.8 | 9.x | Flat config, modern rules |
| Node.js target | 18 | 20+ (LTS) | Required for native fetch, performance |

Also:
- Replace `ttypescript` with standard `tsc` + path aliases via `tsconfig`
- Update AWS SDK v3 to latest (currently pinned at ^3.637-638)
- Audit and update dev dependencies (jest, ts-jest, @types/node)

---

### Phase 5: Developer Experience

**Priority: Lower**

- Improved error messages for common misconfigurations
- `--dry-run` enhancements with detailed diff output
- JSON Schema for organization template validation (IDE autocomplete)
- GitHub Actions workflow templates for CI/CD
- Better documentation with real-world examples

---

## Related Projects

| Project | Relationship |
|---------|-------------|
| [org-formation-cli](https://github.com/org-formation/org-formation-cli) | The original project this fork is based on |
| [aws-resource-providers](https://github.com/org-formation/aws-resource-providers) | Independent CloudFormation Resource Types (`Community::*`). Works with any CF tooling, including aws-landing-formation. Separate release lifecycle. |
| [org-formation-reference](https://github.com/org-formation/org-formation-reference) | Reference landing zone architecture using org-formation |

---

## Attribution

This project is a fork of [org-formation-cli](https://github.com/org-formation/org-formation-cli) by Olaf Conijn, licensed under the MIT License. Original copyright (c) 2019 OlafConijn.

We are grateful for the foundational work of the org-formation community.

---

## License

MIT — see [LICENSE](LICENSE)
