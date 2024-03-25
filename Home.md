# How to

- https://packagist.org/about?type=composer
- https://getcomposer.org/doc/05-repositories.md#path
- https://cs.symfony.com/doc/ruleSets/PSR12.html -- looks like it would be enough, it shomehow could handle psr12 rules and also able to both fix and check the code:
  ```bash
  Available commands:
  check        Checks if configured files/directories comply with configured rules.
  describe     Describe rule / ruleset.
  fix          Fixes a directory or a file.
  help         Display help for a command
  list         List commands
  list-files   List all files being fixed by the given config.
  list-sets    List all available RuleSets.
  self-update  [selfupdate] Update php-cs-fixer.phar to the latest stable version.
  ```
- https://symfony.com/doc/current/contributing/index.html
-
https://mozillascience.github.io/working-open-workshop/
- https://contributing.md/how-to-build-contributing-md/
- https://www.conventionalcommits.org/en/v1.0.0/
- https://www.nobledesktop.com/learn/git/create-a-readme-file
- https://www.freecodecamp.org/news/a-beginners-guide-to-git-what-is-a-changelog-and-how-to-generate-it/
- https://www.freecodecamp.org/news/how-open-source-licenses-work-and-how-to-add-them-to-your-projects-34310c3cf94/
- considerable php+symfony versions:
  | Symfony | minimum PHP | target PHP | BundleClass                                        |
  | ------- | ----------- | ---------- | -------------------------------------------------- |
  | 7.0     | 8.2         | 8.3        | Symfony\Component\HttpKernel\Bundle\AbstractBundle |
  | 6.0     | 8.0.2       | 8.0+       | Symfony\Component\HttpKernel\Bundle\Bundle         |
  | 5.0     | 7.2.5       | 7.2+       | Symfony\Component\HttpKernel\Bundle\Bundle         |
  | 4.0     | 7.1.3       | 7.1+       | Symfony\Component\HttpKernel\Bundle\Bundle         |
  | 3.0     | 5.5.9       | 7.0        | Symfony\Component\HttpKernel\Bundle\Bundle         |
  | 2.7     | 5.3.9       | 5.6        | Symfony\Component\HttpKernel\Bundle\Bundle         |
  - https://symfony.com/releases
  - https://symfony.com/doc/current/bundles.html
  - `devizzent/cebe-php-openapi dev-master requires symfony/yaml ^3.4 || ^4 || ^5 || ^6 || ^7 -> satisfiable by symfony/yaml[v3.4.0-BETA1, ..., 3.4.x-dev, v4.0.0-BETA1, ..., 4.4.x-dev, v5.0.0-BETA1, ..., 5.4.x-dev, v6.0.0-BETA1, ..., 6.4.x-dev, v7.0.0-BETA1, ..., 7.1.x-dev]`
- https://datatracker.ietf.org/doc/html/rfc2119
- https://semver.org/