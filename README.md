# Gorilla DevOps - WordPress Standards

Our public engineering standards for building **WordPress themes and plugins**: how we structure code, version files, write commits, and keep sites fast and secure.

We publish these openly because good standards aren't a secret - they're a discipline. If they help you build better WordPress products, use them. If you work with us, follow them.

> These are our *conventions*, not our products. The standards are public; our boilerplates and plugin code are not.

## Why we have them

Consistent conventions mean any of us (or any contributor) can open any repo and immediately know where things live, how to extend them safely, and how to ship without breaking production. They're also a big part of why our sites score well on performance - see [Loading assets only where they're used](docs/coding-standards.md#performance-load-assets-only-where-theyre-used).

## Contents

- [Git workflow](docs/git-workflow.md) - branches, pull requests, and commit-message format
- [Versioning & file headers](docs/versioning.md) - semantic versioning, per-file versions, update-safety
- [Code style](docs/code-style.md) - PHPDoc, comments, table of contents, alignment
- [Coding standards & security](docs/coding-standards.md) - WordPress standards, escaping/sanitizing, nonces, performance
- [File & folder structure](docs/file-structure.md) - where things go
- [Learning resources](docs/learning-resources.md) - official, free resources to learn WordPress, GeneratePress, Perfmatters, and WooCommerce

## Who we are

[Gorilla DevOps](https://gorilladevops.com/) builds and maintains fast, secure WordPress sites. We work heavily with [GeneratePress](https://generatepress.com/?ref=7960) and [Perfmatters](https://perfmatters.io/?ref=1054) (use code `WPSPEEDEXPERT` for a discount on Perfmatters), and we host on [Kinsta](https://kinsta.com/?kaid=PSJSCYYAXZMF).

> **Affiliate disclosure:** Some links to GeneratePress, Perfmatters, and Kinsta above are affiliate links - if you buy through them, we may earn a commission at no extra cost to you. We recommend these tools because we use them every day, not because of the commission.

## Using these standards

You're welcome to adopt or adapt these for your own team. See [License](#license).

## Contributing

Spotted something to improve? See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

- **Code samples** in this repository are licensed under the [MIT License](LICENSE).
- **Documentation and prose** are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) - reuse and adapt freely, with credit to Gorilla DevOps.
