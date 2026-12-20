# TDD Guard

Last updated: 2026-12-20

> **Fork note**: 이 저장소는 [nizos/tdd-guard](https://github.com/nizos/tdd-guard)의 fork입니다. 원본 프로젝트의 README 핵심 내용과 attribution(작성자·링크·라이선스)을 보존하고, 이 저장소에 실제로 존재하는 파일 구조와 개발 명령을 덧붙였습니다.

[![npm version](https://badge.fury.io/js/tdd-guard.svg)](https://www.npmjs.com/package/tdd-guard)
[![npm downloads](https://img.shields.io/npm/dt/tdd-guard)](https://www.npmjs.com/package/tdd-guard)
[![CI](https://github.com/nizos/tdd-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/nizos/tdd-guard/actions/workflows/ci.yml)
[![Security](https://github.com/nizos/tdd-guard/actions/workflows/security.yml/badge.svg)](https://github.com/nizos/tdd-guard/actions/workflows/security.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> [!IMPORTANT]
> **TDD Guard grew into [Probity](https://github.com/nizos/probity)**: the same
> TDD enforcement, now for Claude Code, Codex, and GitHub Copilot CLI, with
> more reliable validation and no test reporters to set up. New projects should
> start there. TDD Guard remains maintained for the projects that rely on it.

Claude Code를 위한 자동화된 Test-Driven Development(TDD) 강제 도구입니다.

<p align="center">
  <img src="docs/assets/tdd-guard-demo.gif" alt="TDD Guard blocking TDD violations" width="1200">
</p>

TDD Guard ensures Claude Code follows Test-Driven Development principles. When your agent tries to skip tests or over-implement, TDD Guard blocks the action and explains what needs to happen instead.

## 주요 기능 (Features)

- **Test-First Enforcement** - 실패하는 테스트 없이 구현하는 행위를 차단합니다.
- **Minimal Implementation** - 현재 테스트 요구사항을 넘는 구현을 막습니다.
- **Lint Integration** - 프로젝트의 lint 규칙으로 리팩터링을 강제합니다.
- **Customizable Rules** - 프로젝트의 TDD 스타일에 맞게 검증 규칙을 조정할 수 있습니다.
- **Flexible Validation** - 더 빠르거나 더 성능 좋은 모델을 선택할 수 있습니다.
- **Session Control** - 세션 중간에 on/off를 전환할 수 있습니다.

## 시작하기 (Getting Started)

### 요구사항 (Requirements)

- Node.js 22+ (`package.json`의 `engines.node` 기준 `>=22.0.0`)
- 지원되는 테스트 프레임워크. 이 저장소에는 `reporters/` 아래에 Vitest, Jest, Storybook, pytest, PHPUnit, Go, Rust, RSpec, Minitest, .NET(dotnet), JUnit5용 reporter가 포함되어 있습니다.

### 설치 (Installation)

Claude Code에서 프로젝트를 열고 다음을 실행합니다.

1. `/plugin marketplace add nizos/tdd-guard`
2. `/plugin install tdd-guard@tdd-guard`
3. `/tdd-guard:setup`

This adds the marketplace, installs the plugin, and configures the test reporter for your project. You may need to restart your terminal session or IDE extension for the setup skill to appear. For manual installation and configuration, see the [installation guide](docs/installation.md).

수동 설치 시에는 `npm install -g tdd-guard`(또는 `brew install tdd-guard`) 후 Claude Code hooks를 구성하는 방법이 `docs/installation.md`에 안내되어 있습니다.

## 설정 (Configuration)

- [Custom instructions](docs/custom-instructions.md) - Customize TDD validation rules
- [Lint integration](docs/linting.md) - Automated refactoring support
- [Strengthening enforcement](docs/enforcement.md) - Prevent agents from bypassing validation
- [Ignore patterns](docs/ignore-patterns.md) - Control which files are validated
- [Validation Model](docs/validation-model.md) - Choose faster or more capable model
- [All settings](docs/configuration.md) - Complete settings documentation

## 저장소 구조 (Repository Structure)

```
.claude-plugin/    # Claude Code plugin marketplace 정의 (marketplace.json)
plugin/            # plugin 정의, hooks, setup skill
src/               # 핵심 CLI 애플리케이션 (TypeScript)
  cli/ config/ contracts/ guard/ hooks/ linters/ processors/ providers/ storage/ validation/
reporters/         # 언어/프레임워크별 test reporter
  dotnet/ go/ jest/ junit5/ minitest/ phpunit/ pytest/ rspec/ rust/ storybook/ vitest/
test/              # 테스트 스위트 (hooks, integration, utils, artifacts)
docs/              # 문서 및 ADR (docs/adr/)
```

주요 파일: `package.json`(패키지 `tdd-guard` v1.7.0, bin `tdd-guard`), `CLAUDE.md`, `DEVELOPMENT.md`, `CONTRIBUTING.md`.

## 개발 (Development)

```bash
npm install
npm run build             # Build main package and workspace reporters (jest, storybook, vitest)
npm run test              # All unit tests and base integration tests
npm run test:unit         # Fast unit tests only
npm run test:reporters    # Test all reporter implementations
npm run lint              # Check code style and quality
npm run format            # Auto-format code with Prettier
npm run checks            # Run all checks: typecheck, lint, format, and test
```

reporter 테스트에는 Python, PHP/Composer, Go, Ruby/Bundler, Rust/Cargo 등 언어별 도구가 추가로 필요합니다. 자세한 내용은 [DEVELOPMENT.md](DEVELOPMENT.md)를 참고하세요.

### Contributing

Contributions are welcome! See the [contributing guidelines](CONTRIBUTING.md) to get started.

**Contributors:**

- Python/pytest support: [@Durafen](https://github.com/Durafen)
- PHP/PHPUnit support: [@wazum](https://github.com/wazum)
- Rust/cargo support: [@104hp6u](https://github.com/104hp6u)
- Go support: [@sQVe](https://github.com/sQVe), [@wizzomafizzo](https://github.com/wizzomafizzo)
- Storybook support: [@akornmeier](https://github.com/akornmeier)
- Ruby/RSpec & Minitest support: [@Hiro-Chiba](https://github.com/Hiro-Chiba)

## 보안 (Security)

TDD Guard hooks run with your user permissions. We maintain automated security scanning, dependency audits, and welcome source code review. See [Claude Code's security considerations](https://docs.anthropic.com/en/docs/claude-code/hooks#security-considerations) for more on hook safety.

## 지원 (Support)

- [Discussions](https://github.com/nizos/tdd-guard/discussions) - Ask questions and share ideas
- [Issues](https://github.com/nizos/tdd-guard/issues) - Report bugs and request features

## 라이선스 (License)

[MIT](LICENSE). 원본 프로젝트: [nizos/tdd-guard](https://github.com/nizos/tdd-guard) (author: Nizar Selander).
