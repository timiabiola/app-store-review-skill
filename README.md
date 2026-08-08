# App Store Review Guidelines Skill

An AI agent skill that exhaustively evaluates iOS, macOS, tvOS, watchOS, and visionOS app code against **every point** in Apple's App Store Review Guidelines.

**Supports:** Swift, Objective-C, **React Native**, and **Expo** apps

## Credit

This skill is a maintained fork of [**safaiyeh/app-store-review-skill**](https://github.com/safaiyeh/app-store-review-skill), created and originally authored by [**@safaiyeh**](https://github.com/safaiyeh). All credit for the original structure, research, and guideline coverage goes to them. This fork is republished under the same MIT license (see [LICENSE](LICENSE)) with an update layered on top — see below.

## What's new in this fork (August 2026)

Apple began actively enforcing **Guideline 5.6.3** against apps that show a rating/review prompt (`SKStoreReviewController.requestReview()` / `AppStore.requestReview()`) during onboarding, before the user has done anything meaningful in the app. This isn't a new guideline on paper, but it's a new enforcement pattern in 2026 — apps that previously shipped this pattern without issue are now being rejected on resubmission.

This fork adds a new **[5.6 App Store Customer Experience (Ratings & Review Prompts)](rules/5-legal.md#56-app-store-customer-experience-ratings--review-prompts)** section covering:
- What's now banned (review prompts in onboarding, permission-priming screens, gated progress)
- What's required instead (prompting after a genuine "happy moment," per Apple's HIG)
- Swift and React Native/Expo code patterns to flag

It's also referenced in the main [SKILL.md](SKILL.md) risk table, quick-reference patterns, and pre-submission checklist.

Sources: [RevenueCat — Move your rating prompt out of onboarding](https://www.revenuecat.com/blog/engineering/dont-prompt-ratings-during-onboarding/), [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).

## Installation

### Claude Code Plugin Marketplace / skills.sh

```bash
npx skills add timiabiola/app-store-review-skill
```

### Manual install

Clone or copy this repo's contents into your agent's skills directory (e.g. `~/.claude/skills/app-store-review/` for Claude Code, `~/.agents/skills/app-store-review/` for Codex).

## Setup

### Supported AI Agents

This skill works with AI coding agents that support the skills.sh standard or Claude Code's Skill format:

- [Claude Code](https://claude.ai/code)
- [Codex](https://openai.com/codex/)
- [Cursor](https://cursor.sh)
- [Windsurf](https://codeium.com/windsurf)
- And other compatible agents

### How It Works

1. **Install the skill** in your project using the command above
2. **Start your AI agent** in the project directory
3. **Ask for an App Store review** - the agent will automatically load relevant guidelines
4. **Review the findings** - the agent identifies potential rejection issues with code references

### Example Prompts

```
"Review this app for App Store compliance"
"Check if my IAP implementation follows Apple's guidelines"
"Audit the privacy and data collection in this React Native app"
"Does this app show a review prompt during onboarding?"
"What App Store issues might block my submission?"
```

## Structure

```
app-store-review-skill/
├── agents/
│   └── openai.yaml             # Codex UI metadata
├── SKILL.md                    # Index with quick reference & checklist
└── rules/
    ├── 1-safety.md             # Section 1: Safety guidelines
    ├── 2-performance.md        # Section 2: Performance guidelines
    ├── 3-business.md           # Section 3: Business guidelines
    ├── 4-design.md             # Section 4: Design guidelines
    └── 5-legal.md              # Section 5: Legal guidelines (incl. 5.6 ratings/review prompts)
```

## Coverage

This skill covers **ALL 5 major sections** with **EVERY guideline point**:

### [1. Safety](rules/1-safety.md)
- 1.1 Objectionable Content (1.1.1-1.1.7)
- 1.2 User-Generated Content & Creator Content
- 1.3 Kids Category (parental gates, privacy, analytics)
- 1.4 Physical Harm (medical apps, drug dosage, substances)
- 1.5 Developer Information
- 1.6 Data Security
- 1.7 Reporting Criminal Activity

### [2. Performance](rules/2-performance.md)
- 2.1 App Completeness (final versions, IAP)
- 2.2 Beta Testing
- 2.3 Accurate Metadata (2.3.1-2.3.13)
- 2.4 Hardware Compatibility (2.4.1-2.4.5)
- 2.5 Software Requirements (2.5.1-2.5.18)

### [3. Business](rules/3-business.md)
- 3.1 Payments (IAP, subscriptions, external links, crypto)
- 3.1.1-3.1.5 In-App Purchase rules
- 3.2 Other Business Models (acceptable/unacceptable)

### [4. Design](rules/4-design.md)
- 4.1 Copycats
- 4.2 Minimum Functionality
- 4.3 Spam
- 4.4 Extensions (keyboard, Safari)
- 4.5 Apple Sites and Services
- 4.7 Mini Apps, Chatbots, Game Emulators
- 4.8 Login Services
- 4.9 Apple Pay
- 4.10 Monetizing Built-In Capabilities

### [5. Legal](rules/5-legal.md)
- 5.1 Privacy (data collection, use, sharing, health, kids, location)
- 5.2 Intellectual Property
- 5.3 Gaming, Gambling, Lotteries
- 5.4 VPN Apps
- 5.5 Mobile Device Management
- **5.6 App Store Customer Experience — Ratings & Review Prompts** *(new, August 2026)*

## Features

- **Modular structure** - Agent loads only relevant sections
- **2000+ lines** of comprehensive guidelines
- **Checklists** for every guideline point
- **Code patterns** for Swift AND React Native/Expo
- **Package references** for both Expo and bare React Native
- **Quick reference** for high-risk rejection patterns
- **Pre-submission checklist** in main SKILL.md

## React Native / Expo Support

Each rule file includes:
- TypeScript/JavaScript code patterns to flag
- Expo package recommendations (preferred)
- Bare React Native package alternatives
- React Native-specific checklists

Key packages covered:
- `expo-tracking-transparency` / `react-native-tracking-transparency`
- `expo-in-app-purchases` / `react-native-iap`
- `expo-secure-store` / `react-native-keychain`
- `expo-apple-authentication` / `@invertase/react-native-apple-authentication`
- `expo-local-authentication` / `react-native-biometrics`
- `expo-store-review` / `react-native-store-review`

## What It Checks

### Critical Issues (Immediate Rejection)
- Private API usage
- Hardcoded secrets/credentials
- External payment for digital goods
- On-device cryptocurrency mining
- Dynamic code execution

### High-Risk Issues
- Missing App Tracking Transparency
- Account creation without deletion
- IAP without restore purchases
- UGC without moderation
- Kids apps without parental gates
- Review/rating prompt shown during onboarding *(enforced since 2026)*

### Medium-Risk Issues
- Vague purpose strings
- Over-requesting permissions
- Unjustified background modes
- References to other platforms

## When It Triggers

The skill activates when working on:
- App Store submission preparation
- Code compliance review
- Payment/StoreKit implementation
- Privacy and data handling
- User-generated content features
- Kids Category apps
- Health/medical apps
- VPN/MDM apps
- Gambling/lottery apps
- Onboarding flow design (rating/review prompt placement)

## License

MIT — original work Copyright (c) 2026 safaiyeh. See [LICENSE](LICENSE).
