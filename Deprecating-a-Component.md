First update npmjs.org:

1. In the component's package.json, prepend the description with "DEPRECATED - ".
2. In the component's README.md, put something like "This component is deprecated and has been moved to @paprika/newpackage".
3. Run `yarn changeset` and mark the component for a patch.
4. Merge the above changes.
5. Manually [run the **full** release, or wait for it to run](https://github.com/acl-services/paprika/wiki/Releases#release-on-semaphore).

Once the release is done, clean up:

1. Delete the package from the codebase.
2. Run `npm deprecate @paprika/oldpackage "Moved to @paprika/newpackage"`