# Contributing

**Canonical home: [gitlab.com/idev-systems/labs/netsuite-ts-sdf-template](https://gitlab.com/idev-systems/labs/netsuite-ts-sdf-template)** — development, issues, and merge requests happen there. The GitHub copy is a read-only mirror.

## Where to Contribute

- **Issues:** open them on [GitLab](https://gitlab.com/idev-systems/labs/netsuite-ts-sdf-template/-/work_items). Issues are disabled on GitHub.
- **Changes:** open a [merge request on GitLab](https://gitlab.com/idev-systems/labs/netsuite-ts-sdf-template/-/merge_requests). Pull requests opened on GitHub are not reviewed or merged, because the mirror overwrites GitHub with GitLab's history on every sync.

## Making a Change

1. Open an issue describing the change, or pick an existing one.
2. Fork the project on GitLab and create a branch named after the issue, such as `18-github-mirror`.
3. Make the change in `src/TypeScripts/`. Never edit the transpiled output in `src/FileCabinet/SuiteScripts/`.
4. Run the checks:

   ```bash
   yarn lint
   yarn build
   yarn test
   ```

5. Start the commit summary with the issue number and a type, such as `#18 docs: add the contributing guide`.
6. Open a merge request against `main` and link the issue. Its title takes the same form as the commit summary: merge requests are squashed on merge, and the squashed commit takes the title. The pipeline runs the same three checks.

## License

By contributing, you agree that your contributions are licensed under the project's [MIT License](LICENSE).
