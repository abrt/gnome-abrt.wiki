1. Run `tito tag --use-version=x.y.z`, where
    * `x = x + 1; y = 0; z = 0` for __major__ releases (significant changes/new features, backwards compatibility is essentially broken)
    * `y = y + 1; z = 0` for __minor__ releases (backwards-compatible changes/features)
    * `z = z + 1` for __bug-fix__ releases (no changes besides bug fixes)
2. Run `git push <remote>` and `git push <remote> <new-version>`
3. Publish a new release for the tag in https://github.com/abrt/gnome-abrt/releases/new
4. Write a short overview in https://github.com/abrt/abrt.github.io/
    * Unless there really is nothing interesting