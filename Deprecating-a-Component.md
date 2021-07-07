1. In the component's package.json, prepend the description with "DEPRECATED - ".
2. In the component's README.md, put something like "This component is deprecated and has been moved to @paprika/xxx".
3. Merge the above changes (so they get deployed to npmjs.org).
4. Delete the package from the codebase.