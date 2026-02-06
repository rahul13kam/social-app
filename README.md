Social App

Welcome, friends! 👋
This repository contains the source code for the Social App.

Get the app

Web: bsky.app

iOS: App Store

Android: Play Store

Development Resources

This is a React Native application written in TypeScript. It is built on top of the atproto TypeScript packages (such as @atproto/api
), which are open source and maintained in a separate repository:

https://github.com/bluesky-social/atproto

The repository also contains a small amount of Go code located in ./bskyweb/. This code is used for a web service that serves the React Native Web application.

To get started with development, please refer to the build documentation:

Build Instructions

About AT Protocol

The Authenticated Transfer Protocol (AT Protocol / atproto) is a decentralized social media protocol. You don’t need to understand atproto to work on this application, but familiarity with it can be helpful.

Learn more at:

Overview & Guides

GitHub Discussions
 — a great place to ask questions

Protocol Specifications

Self-authenticating data structures (blog post)

The Social App uses schemas and APIs defined within the AT Protocol framework. These schemas (called Lexicons) live under the namespace:

app.bsky.*

Contributions

Note
We accept contributions, but we prioritize high-quality issues and pull requests. Following the guidelines below helps ensure more timely reviews.

Rules

We may not respond to every issue or pull request.

Issues or pull requests may be closed without detailed feedback.

Discussions may be locked if they receive excessive attention.

We do not provide support for build-related issues.

Guidelines

Please check for existing issues before opening a new one.

Open an issue and allow time for discussion before submitting a pull request.

Avoid pull requests that:

Rename “Post” to “Skeet”

Refactor major architecture (for example, replacing React Query with Redux Toolkit)

Add entirely new features without prior discussion

We serve a wide and diverse community, and our team continuously evaluates priorities. Well-scoped, clearly written pull requests that solve real problems are always appreciated. For ideas outside the current scope, forking is encouraged.

Forking Guidelines

You have our blessing 🪄✨ to fork this application.
However, it’s important to be very clear to users when distributing a fork.

Please ensure that you:

Change all branding in both the repository and UI

Update support links (feedback, email, terms of service, etc.) to your own

Replace analytics and error-tracking systems with your own

Security Disclosures

If you discover a security issue, please report it via email:

📧 security@bsky.app

This email is automatically shared with the entire team, and we will respond promptly.

Building on AT Protocol

Social App is built on the AT Protocol, a flexible technology designed to ensure developers are never locked out of the ecosystems they help build. With atproto, third-party integrations can be as seamless as first-party ones, including:

Custom feeds

Federated services

Third-party clients

License

This project is licensed under the MIT License.
See LICENSE
 for full details.

Bluesky Social PBC has also committed to a software patent non-aggression pledge.
For more information, see the original announcement:
https://bsky.social/about/blog/10-01-2025-patent-pledge

Maintained / Presented By

Rahul Kamble
Frontend Developer

This repository is maintained by Rahul Kamble for learning, experimentation, and frontend development practice.

P.S.

We ❤️ you and all of the ways you support the open-source community.
Thank you for helping make projects like this better!

If you want, I can also:

Rename AT Protocol references

Make it 100% original / fork-safe

Adjust wording for job applications

Add screenshots & badges
