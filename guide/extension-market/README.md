<p align="center">
  <a href="../../README.md"><img src="../../assets/navigation/home.svg" alt="Overview" width="224"></a>
  <a href="../../releases/desktop/README.md"><img src="../../assets/navigation/desktop.svg" alt="Agentic Prism" width="224"></a>
  <a href="../../releases/server/README.md"><img src="../../assets/navigation/server.svg" alt="Agentic Prism Server" width="224"></a>
  <br>
  <a href="../../releases/plugin/README.md"><img src="../../assets/navigation/plugin.svg" alt="Agentic Prism Plugin" width="224"></a>
  <a href="../../guide/developer-market/README.md"><img src="../../assets/navigation/developer.svg" alt="The Developer Market" width="224"></a>
  <a href="../../guide/extension-market/README.md"><img src="../../assets/navigation/extension-active.svg" alt="The Extension Market (current page)" width="224"></a>
</p>

![The Extension Market — Discover, build and share Prism tools.](../../assets/banners/extension.svg)

# The Extension Market support

[Visit The Extension Market](https://theextensionmarket.com/) · [Follow on LinkedIn](https://www.linkedin.com/showcase/147147883) · [All Agentic Prism products](../../README.md)

| I need help with… | Where to start |
| --- | --- |
| Finding an extension | Search the [catalog](https://theextensionmarket.com/#catalog) or browse [creators](https://theextensionmarket.com/creators). Check the publisher and version. |
| Preparing a release | Follow the [authoring guide](https://theextensionmarket.com/build-extension) to check the package files and release format. |
| Signing in to publish | Open [Publish an extension](https://theextensionmarket.com/publish) with the GitHub account you use as the publisher. |
| Using a package in Desktop | Check [Desktop compatibility and installation](../08-growth.md#extensions). A listing alone does not guarantee that your build can install it. |

## Choose a package

Open a listing and check the creator, supported platforms, version, maintenance status and repository. Use the release asset named `extension.zip`. GitHub’s automatic source archives have a different layout. If a release disappears, check whether its owner renamed the repository, made it private or removed the asset.

In a compatible Desktop preview, open **Extensions → Add Extension**. Choose **Review** on a listing or **From ZIP** for a local copy. [Check and activate the package](../08-growth.md#install-web-extension) before launching a page. An extension listing is separate from the availability of Prism Desktop.

<a id="publish"></a>
## Take a web extension from a draft to the catalog

1. **Start with your publisher ID.** Sign in with GitHub through the [authoring guide](https://theextensionmarket.com/build-extension). Use the assigned namespace, such as `github-12345`. Download the starter and offline checker. Keep the checker and authoring instructions outside the ZIP.
2. **Prepare the package.** Keep `agentic-extension.json` at the archive root. Check the schema, entry files, platform list, icon and version against the current Market starter. Document the browser and Prism version you actually tested. [Preview artwork, themes and tool menus](../08-growth.md#extension-artwork) inside Prism.
3. **Check before locking the release.** For example, run `python3 check-extension.py extension.zip --publisher github-12345 --tag v1.0.0` with your own namespace and tag. Resolve errors and rerun the checker. A local Desktop export may need different artwork or metadata for the Market.
4. **Choose visibility first.** Use a personal repository owned by your publishing account. For an owner-only draft, keep it private and grant read-only Contents and Metadata access to the selected repository in the creator dashboard. Keep paid packages and pricing files private. A public GitHub asset is accessible even while its catalog listing is a draft.
5. **Create the GitHub release.** Enable release immutability. In a draft, match the tag to the manifest version, optionally with a leading `v`. Attach `extension.zip` and check it before publishing. The published tag and files are locked.
6. **Import and review.** In [Publish an extension](https://theextensionmarket.com/publish), select the repository and tag or use the latest stable release. Check the imported identity, checksum and availability. Publish an eligible public listing when ready. Private imports stay owner-only.

For an update, revise the changelog, increase the manifest version and repeat the checks with a new tag. If automatic publication is enabled, scheduled checks can publish accepted updates. Otherwise review the draft yourself. Removing a listing cannot recall downloaded copies.

## Get help on GitHub

[Search existing issues](https://github.com/13garth/agentic-prism-releases/issues?q=is%3Aissue%20%22The%20Extension%20Market%22) first. If you find the same problem, add any new information there. Otherwise, choose a form below to apply the **The Extension Market** label. For a problem inside the local Desktop workspace, use [Agentic Prism support](../../README.md#support) and mention this Market.

[Ask for help](https://github.com/13garth/agentic-prism-releases/issues/new?template=10-extension-market-ask-for-help.yml) · [Report a bug](https://github.com/13garth/agentic-prism-releases/issues/new?template=11-extension-market-report-a-bug.yml) · [Suggest a feature](https://github.com/13garth/agentic-prism-releases/issues/new?template=12-extension-market-feature-request.yml)

Include your browser, whether you used the catalog or creator dashboard and the last step that worked. For an import problem, describe the check that failed in your own words.

**GitHub issues are public.** Keep repository credentials, private links, source code, packages, pricing files and signed download URLs private. Omit screenshots, logs and personal information. For questions about your own data, use the Market’s [private request form](https://theextensionmarket.com/privacy#requests).

Brought to you by [Agentic Prism](https://agenticprism.online/) · [Market support](../../README.md#market-support)
