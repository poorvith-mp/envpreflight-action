# envpreflight-action

Official GitHub Action for [envpreflight](https://github.com/poorvith-mp/envpreflight).

Pre-flight checks your CI runner environment (Node, Python, Go, Rust, services, ports, environment variables, and monorepo workspaces) with inline GitHub workflow annotations (`::error`, `::warning`) and automated GitHub Actions Step Summaries.

## Usage

```yaml
- name: Verify Environment Pre-Flight
  uses: poorvith-mp/envpreflight-action@v1
  with:
    version: '1.1'
    skip: 'ports,docker'
```

### Inputs

| Input | Description | Default |
|---|---|---|
| `version` | Version of `@envpreflight/cli` to run | `'1.1'` |
| `skip` | Comma-separated check IDs or categories to skip | `'ports,docker'` |
| `cwd` | Working directory to execute checks | `'.'` |

## License

MIT © [Poorvith M P](https://poorvithmp.com)
