> ℹ️ Issues for this repository are tracked on [Phabricator](https://phabricator.wikimedia.org/project/board/5563/) - ([Click here to open a new one](https://phabricator.wikimedia.org/maniphest/task/edit/form/1/?tags=wikibase_cloud
))

# mediawiki-tars
These tarballs contain Wikibase releases, cloned with submodules but stripped of git-related data.

## How to use
> [!NOTE]
> In most cases you will want to use [`archiver`](https://github.com/wbstack/mediawiki-tars/actions/workflows/archiver.yml). [`packager`](https://github.com/wbstack/mediawiki-tars/actions/workflows/packager.yml) is provided for situations when the release you want is not available in the [mediawiki.org ExtensionDistributor](https://www.mediawiki.org/wiki/Special:ExtensionDistributor/ExtensionDistributor). However, it currently has issues pulling Wikibase submodules due to Phabricator's strict rate limiting.

- Run the [`archiver`](https://github.com/wbstack/mediawiki-tars/actions/workflows/archiver.yml) GitHub Action workflow to download a new tarball from the [mediawiki.org ExtensionDistributor](https://www.mediawiki.org/wiki/Special:ExtensionDistributor/ExtensionDistributor).
- Run the [`packager`](https://github.com/wbstack/mediawiki-tars/actions/workflows/packager.yml) GitHub Action workflow to create a new tarball from a checked out git repository.

## Background
We tried to use the extension archives distributed by the WMF https://phabricator.wikimedia.org/T361202#9739913

But they don't seem to be kept long enough around for us https://github.com/wbstack/mediawiki/pull/443
