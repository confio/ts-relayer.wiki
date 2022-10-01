Instructions how to release ts-relayer:

1. Merge every PR to main
2. Clean install `git clean -xdf && yarn`
3. Set version: `yarn changeset version` and commit changes
4. Build: `yarn build`
5. Publish and tag: `yarn changeset publish && git push && git push --tags`
