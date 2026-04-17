# driftwatch

> CLI tool to detect and report configuration drift across cloud environments

---

## Installation

```bash
go install github.com/yourusername/driftwatch@latest
```

Or build from source:

```bash
git clone https://github.com/yourusername/driftwatch.git
cd driftwatch
go build -o driftwatch .
```

---

## Usage

```bash
# Scan your cloud environment for configuration drift
driftwatch scan --provider aws --region us-east-1

# Compare current state against a baseline
driftwatch diff --baseline ./baseline.json --output table

# Export a drift report
driftwatch report --format json --out drift-report.json
```

**Example output:**

```
[DRIFT] ec2/i-0abc123  security_groups  expected: [sg-001]  got: [sg-001, sg-099]
[DRIFT] s3/my-bucket   versioning       expected: enabled    got: disabled
[OK]    rds/prod-db    multi_az         expected: true       got: true

2 drift(s) detected across 3 resources.
```

---

## Configuration

driftwatch looks for a config file at `~/.driftwatch/config.yaml` by default. You can specify a custom path with `--config`.

```yaml
provider: aws
region: us-east-1
baseline: ./baseline.json
```

---

## License

MIT © 2024 [yourusername](https://github.com/yourusername)