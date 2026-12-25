# Changelog


## [6.1.7-10](https://github.com/eea/ied-backend/releases/tag/6.1.7-10) - 2026-12-25T01:25:25Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-5 ~ 6.1.7-6 

##### eeacms/plone-backend:[6.1.7-6](https://github.com/eea/plone-backend/releases/tag/6.1.7-6)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.7 ~ 1.8

### Dependency updates

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.7 ~ 1.8


## [6.1.7-9](https://github.com/eea/ied-backend/releases/tag/6.1.7-9) - 2026-12-23T19:35:22Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-4 ~ 6.1.7-5 

##### eeacms/plone-backend:[6.1.7-5](https://github.com/eea/plone-backend/releases/tag/6.1.7-5)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.4 ~ 1.5

* Fix: Replace ``pkg_resources`` with ``importlib.metadata`` in ``@system``
 endpoint for Python 3.13 / setuptools compatibility.
 [avoinea]
* Change: Bump ``betterleaks-action`` to ``v0.3.0``.
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.5 ~ 9.0

* Breaking: Remove legacy captcha browser views and REST API endpoints and add
 upgrade step to clean up legacy captcha registry records.
 [jladage, avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.3 ~ 14.4

* Bug fix: working copies of folderish content get a complete "Initial
 version". Reverting a working copy to it no longer empties it and no longer
 makes Apply fail with "Unauthorized" - refs #311249
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 14.0 ~ 15.0

* Breaking: Move Flourish visualization browser views and FTI to ``eea.website.policy``.
  [jladage, avoinea]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.3 ~ 14.4

* Bug fix: working copies of folderish content get a complete "Initial
  version". Reverting a working copy to it no longer empties it and no longer
  makes Apply fail with "Unauthorized" - refs #311249
  [dobri1408]


## [6.1.7-8](https://github.com/eea/ied-backend/releases/tag/6.1.7-8) - 2026-12-23T01:57:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-3 ~ 6.1.7-4 

##### eeacms/plone-backend:[6.1.7-4](https://github.com/eea/plone-backend/releases/tag/6.1.7-4)
###### Internal

- ci(betterleaks): use the shared EEA action and add a weekly history audit - [valentinab25 - [`a936721`](https://github.com/eea/plone-backend/commit/a9367219cf93758c8e87a1cc483427b1724c104f)]

### Internal

- ci(betterleaks): use the shared EEA action and add a weekly history audit - [valentinab25 -  [`6a66060`](https://github.com/eea/ied-backend/commit/6a6606039c1e9e2f8e643fb8052831a8d32ba0e5)]

## [6.1.7-7](https://github.com/eea/ied-backend/releases/tag/6.1.7-7) - 2026-12-22T18:53:27Z

### Internal

- chore: build and push amd64+arm64 images from Jenkins on one agent

One docker agent for the whole job, no Rancher 1 upgrade stage, and the
devel image (when DEVEL_IMAGE is set) pushed multi-arch as :latest. - [valentinab25 -  [`33c53ef`](https://github.com/eea/ied-backend/commit/33c53ef957374e8cf194174745d0cedf0e411720)]

## [6.1.7-6](https://github.com/eea/ied-backend/releases/tag/6.1.7-6) - 2026-12-19T00:44:18Z

### Dependency updates

#### Removed packages

##### [Products.CMFEditions](https://pypi.org/project/Products.CMFEditions/#changelog): 4.0.2

### Internal

- fix: Drop the old Products.CMFEditions pin

The version now comes from the plone-backend base image, like the
other Plone packages. The pin was copied from another backend and
nothing here needs it. - [Razvan Miu -  [`738e145`](https://github.com/eea/ied-backend/commit/738e145f05c8fc432cac9cf695a0269799c33860)]
- ci: pin betterleaks to 1.5.0 (2.x rejects --report-format) - [Dobricean Ioan Dorian -  [`2111346`](https://github.com/eea/ied-backend/commit/2111346b1d505ea2fd2b7a9ac3d3c63cbe49fa59)]

## [6.1.7-4](https://github.com/eea/ied-backend/releases/tag/6.1.7-4) - 2026-12-18T00:43:20Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 13.0 ~ 14.0

* Fix: Move the ``eea-dataconnector-virtual-ids`` ZCML feature into
  ``meta.zcml`` (included from ``configure.zcml``), reject non-dict/empty/
  multi-statement parsed SQL with ``ValueError`` across connector execution
  and distinct refresh, use unqualified column names on outer ``UNION``
  ``WHERE`` filters, and warn on undeclared stored filters during distinct
  refresh - refs #310349
  [eea]
* Fix: Match numeric cells against string candidates via canonical number text
  in ``queryfilter`` (and format integral floats as integers in
  ``distinct_column_values``), return empty results on CSV virtual pages when
  the pinned ID column is absent, wrap ``GROUP BY``/``HAVING`` and guard empty
  SQL in ``_build_distinct_sql``, apply stored non-ID filters during distinct
  value queries, log dropped pinned-ID overrides, omit upstream endpoint URLs
  from public ``BadGateway``/``GatewayTimeout`` messages, and declare the
  ``eea-dataconnector-virtual-ids`` ZCML feature - refs #310349
  [eea]
* Feature: Merge stored ``data_query`` presets with request filters on virtual
  containers and virtual pages (contexts with ``virtual_id_parameter``):
  ``@connector-data`` endpoints drop the container's ID default while keeping
  other stored presets, request filters add or replace by index except the
  pinned virtual ID on virtual pages, and page expansions keep all stored
  filters including the ID default. Note for IED: this changes stored-filter
  handling on the ``facility`` virtual container while leaving non-virtual
  connector pages unchanged - refs #310349
  [eea]
* Fix: Omit the empty ``data`` placeholder from unexpanded ``connector-data``
  component responses (return ``@id``, ``path``, and ``payload`` only) so
  ``volto-datablocks`` does not cache an empty result and suppress its own
  fetch - refs #310349
  [eea]
* Fix: Pin the virtual page's own ``virtual_id_parameter`` row in canonical
  ``data_query`` (dropping request filters for that index) for both Discodata
  and CSV/file providers so callers can add filters without replacing or
  removing the virtual ID - refs #310349
  [eea]
* Feature: Add public ``distinct_column_values`` helper in
  ``eea.api.dataconnector.adapter`` to fetch paged distinct column values from
  a connector's SQL reusing Discodata timeouts and circuit breakers -
  refs #310349
  [eea]
* Feature: Treat a virtual container's ``virtual_id_parameter`` as an
  implicitly declared parameter for SQL filtering and the ``@connector-data``
  cache key (with explicit ``table*param`` declarations winning), and require
  it on virtual pages while keeping it optional on the container itself -
  refs #310349
  [eea]
* Fix: Allow-list ``@connector-data`` request parameters per provider type
  (declared ``parameters``, ``p``, ``nrOfHits``, and conditional
  ``db_version`` for Discodata; CSV header columns, ``p``, and ``nrOfHits``
  for File/CSV) for execution, cache key, and echoed ``payload``, normalize
  the cache key independently of the echoed payload, and log a one-time
  warning per provider path and parameter name when a dropped Discodata name
  matches a result column - refs #310348
  [razvanMiu]
* Change: Discodata providers with no declared ``parameters`` no longer
  filter by URL or request-body names - refs #310348
  [razvanMiu]
* Change: An undeclared request name that matches a result column no longer
  filters rows - refs #310348
  [razvanMiu]
* Fix: Typed ``name:float`` filters now apply, and parameter names containing
  ``float`` are no longer mangled - refs #310348
  [razvanMiu]
* Fix: File/CSV providers now paginate from URL ``p`` and ``nrOfHits``
  parameters - refs #310348
  [razvanMiu]
* Change: The echoed ``payload`` omits names that are not allowed, except
  ``db_version`` which is always echoed (the client's valid value or
  ``latest``), as before this release. Until ``eea/volto-datablocks#167``
  ships, SSR preload misses (one extra POST per datablock, same backend cache
  entry, no extra Discodata load) for visitors whose URL carries an unallowed
  name and for blocks whose config form carries an undeclared name - refs
  #310348
  [razvanMiu]
* Change: ``extra_conditions`` is no longer accepted from requests (no
  released frontend sent it) - refs #310348
  [razvanMiu]
* Change: The connector's stored ``data_query`` (editor-saved filter) now also
  applies on the classic ``@@provided_data`` table and the
  ``@@download-provider-data`` xlsx export, so they match what the charts
  show - refs #310348
  [razvanMiu]
* Fix: ``db_version`` is accepted only as a single identifier token (letters,
  digits, underscore); non-string, repeated, and other invalid values no
  longer answer 500 and fall back to ``latest`` - refs #310348
  [razvanMiu]
* Fix: Discodata requests use a 5.0s connect and 30.0s read timeout, tuned by
  ``DISCODATA_CONNECT_TIMEOUT``, ``DISCODATA_READ_TIMEOUT`` and
  ``DISCODATA_TIMEOUT``; failures answer 502 and timeouts answer 504 instead
  of returning empty data - refs #310184
  [razvanMiu]
* Fix: A SQL error answered with ``{"errors": ...}`` is logged as a warning and
  cached as empty results - refs #310184
  [razvanMiu]
* Change: provider ``results`` is always an object keyed by column and ``{}``
  when empty - refs #310184
  [razvanMiu]
* Fix: Discodata transport failures and HTTP 5xx answers open a per-endpoint or
  per-statement circuit breaker for 15.0 seconds, tuned by
  ``DISCODATA_CIRCUIT_COOLDOWN`` (``0`` disables them), so one slow statement
  cannot exhaust every connector - refs #310184
  [razvanMiu]


## [6.1.7-3](https://github.com/eea/ied-backend/releases/tag/6.1.7-3) - 2026-12-17T01:10:37Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-2 ~ 6.1.7-3 

##### eeacms/plone-backend:[6.1.7-3](https://github.com/eea/plone-backend/releases/tag/6.1.7-3)
###### Internal

- chore: build and push amd64+arm64 images from Jenkins

Jenkins builds with buildx, tests the amd64 image, then pushes one
multi-arch tag (latest on master, the git tag on tags) reusing the
tested amd64 layers. The GitHub Actions arm64 workflow is removed. - [valentinab25 - [`141d9a2`](https://github.com/eea/plone-backend/commit/141d9a2b8273bce1ceb6ea222324c4a3176e05c1)]
- chore: drop QEMU install from Jenkinsfile, the agent registers it - [valentinab25 - [`63ad1a3`](https://github.com/eea/plone-backend/commit/63ad1a3a149ceb2ccc5f9503c808575405933b58)]


## [6.1.7-2](https://github.com/eea/ied-backend/releases/tag/6.1.7-2) - 2026-12-16T09:55:10Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-1 ~ 6.1.7-2 

##### eeacms/plone-backend:[6.1.7-2](https://github.com/eea/plone-backend/releases/tag/6.1.7-2)
###### Internal

- chore(docker): disable runtime zope.i18n .mo compilation for read-only rootfs (#15) - [Alin Voinea - [`292b5cc`](https://github.com/eea/plone-backend/commit/292b5ccf57fd36842edc2e52883dfade80b16452)]


## [6.1.7-1](https://github.com/eea/ied-backend/releases/tag/6.1.7-1) - 2026-12-15T16:02:19Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.6-3 ~ 6.1.7-1 

##### eeacms/plone-backend:[6.1.7-1](https://github.com/eea/plone-backend/releases/tag/6.1.7-1)
###### Plone

###### Upgrade 6.1.6 ~ 6.1.7 

* Plone [6.1.7](https://plone.org/download/releases/6.1.7)

###### Internal

- Upgrade Plone backend to 6.1.7

Base image plone/plone-backend:6.1.7, fixing the 20261215 security
advisories. Verified on the built image: Products.CMFPlone 6.1.7,
Products.CMFEditions 4.0.8, Products.CMFDiffTool 4.0.6, AccessControl 7.9.

Full container test suite: 11/11 passed on the built image. - [Alin Voinea - [`8be5647`](https://github.com/eea/plone-backend/commit/8be5647b877122a3cb9646e60c710f04e9b49546)]


## [6.1.6-3](https://github.com/eea/ied-backend/releases/tag/6.1.6-3) - 2026-12-15T14:36:01Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.6-2 ~ 6.1.6-3 

##### eeacms/plone-backend:[6.1.6-3](https://github.com/eea/plone-backend/releases/tag/6.1.6-3)
###### Internal

- ci(jenkins): build, test and push plone-backend image to Docker Hub from Jenkins

On master push eeacms/plone-backend:latest, on tag builds push the git tag,
only after the tests pass. - [valentinab25 - [`627f99c`](https://github.com/eea/plone-backend/commit/627f99c9670813c5c7da9e77f9cd34de414d2a02)]

### Internal

- ci(jenkins): build, test and push ied-backend image to Docker Hub from Jenkins

On master push eeacms/ied-backend:latest, on tag builds push the git tag,
only after the tests pass. - [valentinab25 -  [`3221f68`](https://github.com/eea/ied-backend/commit/3221f68c42222be3de4fc9f4a125ef810427f824)]

## [6.1.6-2](https://github.com/eea/ied-backend/releases/tag/6.1.6-2) - 2026-11-12T00:34:09Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.6-1 ~ 6.1.6-2 

##### eeacms/plone-backend:[6.1.6-2](https://github.com/eea/plone-backend/releases/tag/6.1.6-2)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.2 ~ 14.3

* Change: Support composed image metadata and alt provenance in image blocks - refs #305021
 [razvanMiu]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.2 ~ 14.3

* Change: Support composed image metadata and alt provenance in image blocks - refs #305021
  [razvanMiu]


## [6.1.6-1](https://github.com/eea/ied-backend/releases/tag/6.1.6-1) - 2026-11-10T20:12:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.5-1 ~ 6.1.6-1 

##### eeacms/plone-backend:[6.1.6-1](https://github.com/eea/plone-backend/releases/tag/6.1.6-1)
###### Plone

###### Upgrade 6.1.5 ~ 6.1.6 

* Plone [6.1.6](https://plone.org/download/releases/6.1.6)

###### Internal

- Upgrade Plone backend to 6.1.6

Base image plone/plone-backend:6.1.6, fixing the 20261110 remote code
execution advisory. Verified on the built image: Products.CMFPlone 6.1.6,
Products.CMFEditions 4.0.7, Products.MimetypesRegistry 3.0.2,
plone.batching 2.0.8, plone.restapi 9.15.8 -- the versions named in the
advisory -- plus AccessControl 7.3 -> 7.7 and RestrictedPython 8.3 -> 9.0,
whose guarded_sorted/guarded_tuple/guarded_bytes keep bytes/sorted/tuple/zip
available to restricted code.

No conflicts between constraints.txt and the 6.1.6 dist constraints.
Full container test suite: 11/11 passed on the built image.

Held back on purpose:
- collective.taxonomy==3.1.8dev1 (collective/collective.taxonomy#172 open) - [Alin Voinea - [`3134e39`](https://github.com/eea/plone-backend/commit/3134e39fd2f1e59a0f9b56c1f5484485cd619f50)]


## [6.1.5-2](https://github.com/eea/ied-backend/releases/tag/6.1.5-2) - 2026-10-30T11:43:24Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-24 ~ 6.1.5-1 

##### eeacms/plone-backend:[6.1.5-1](https://github.com/eea/plone-backend/releases/tag/6.1.5-1)
###### Plone

###### Upgrade 6.1.4 ~ 6.1.5 

* Plone [6.1.5](https://plone.org/download/releases/6.1.5)

###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.15 ~ 1.16

###### [dnspython](https://pypi.org/project/dnspython/#changelog): 2.8.0 ~ 2.9.1

###### [eventlet](https://pypi.org/project/eventlet/#changelog): 0.41.0 ~ 0.41.3

###### [greenlet](https://pypi.org/project/greenlet/#changelog): 3.5.0 ~ 3.5.6

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.5.0 ~ 3.6.0

###### [pyasn1](https://pypi.org/project/pyasn1/#changelog): 0.6.3 ~ 0.6.5

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.5 ~ 3.4.8

###### [requests-futures](https://pypi.org/project/requests-futures/#changelog): 1.0.2 ~ 1.1.0

###### [sentry-sdk](https://pypi.org/project/sentry-sdk/#changelog): 2.58.0 ~ 2.73.0

###### Internal

- Upgrade Plone backend to 6.1.5 (#14)

* Upgrade Plone backend to 6.1.5

Base image plone/plone-backend:6.1.5 (last maintenance release of the 6.1 series).

Drop the explicit Products.isurlinportal==3.1.0 install: Plone 6.1.5 already
ships 3.1.0 (verified on the built image), so the security fix from the
20260302 advisory now comes from the base image.

* Upgrade picked pins

Patch/minor bumps within the same major:
python-ldap 3.4.5 -> 3.4.8, collective.exportimport 1.15 -> 1.16,
amqp 5.3.1 -> 5.4.1, dnspython 2.8.0 -> 2.9.1, eventlet 0.41.0 -> 0.41.3,
greenlet 3.5.0 -> 3.5.6, ijson 3.5.0 -> 3.6.0, pyasn1 0.6.3 -> 0.6.5,
requests-futures 1.0.2 -> 1.1.0, sentry-sdk 2.58.0 -> 2.73.0.

Held back on purpose:
- elasticsearch 8.x / elastic-transport 8.x (9.x requires an ES 9 server)
- yafowil stack 4.x (must be upgraded together with pas.plugins.*)
- collective.taxonomy==3.1.8dev1 (collective/collective.taxonomy#172 still open) - [Alin Voinea - [`d2f7142`](https://github.com/eea/plone-backend/commit/d2f71424773f0fc57d1e42a25df7c26e4a40536b)]


## [6.1.4-80](https://github.com/eea/ied-backend/releases/tag/6.1.4-80) - 2026-10-30T00:40:33Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-23 ~ 6.1.4-24 

##### eeacms/plone-backend:[6.1.4-24](https://github.com/eea/plone-backend/releases/tag/6.1.4-24)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.1 ~ 14.2

* Feature: enrich serialized internal Image blocks with the permission-safe
 live Image title, lazily classify legacy alt provenance, and remove the
 transient title again during deserialization (issue #305021).
 [razvanMiu]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.1 ~ 14.2

* Feature: enrich serialized internal Image blocks with the permission-safe
  live Image title, lazily classify legacy alt provenance, and remove the
  transient title again during deserialization (issue #305021).
  [razvanMiu]


## [6.1.4-79](https://github.com/eea/ied-backend/releases/tag/6.1.4-79) - 2026-10-13T23:38:57Z

### Dependency updates

##### [eea.api.versions](https://github.com/eea/eea.api.versions/releases): 1.4 ~ 1.5

* Change: fix: sort versions by effective date instead of creation date - refs #309424
  [ana-oprea]


## [6.1.4-78](https://github.com/eea/ied-backend/releases/tag/6.1.4-78) - 2026-10-02T00:57:54Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-22 ~ 6.1.4-23 

##### eeacms/plone-backend:[6.1.4-23](https://github.com/eea/plone-backend/releases/tag/6.1.4-23)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.0 ~ 14.1

* Change: Add children sort_order and sort_on for given portal_types to sort
 [nileshgulia1]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.0 ~ 14.1

* Change: Add children sort_order and sort_on for given portal_types to sort
  [nileshgulia1]


## [6.1.4-77](https://github.com/eea/ied-backend/releases/tag/6.1.4-77) - 2026-10-01T00:32:55Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-21 ~ 6.1.4-22 

##### eeacms/plone-backend:[6.1.4-22](https://github.com/eea/plone-backend/releases/tag/6.1.4-22)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.9 ~ 14.0

* Change: Revert to no subsite logo behavior, not needed 
 [tedw87]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.9 ~ 14.0

* Change: Revert to no subsite logo behavior, not needed 
  [tedw87]


## [6.1.4-76](https://github.com/eea/ied-backend/releases/tag/6.1.4-76) - 2026-09-30T00:00:27Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-20 ~ 6.1.4-21 

##### eeacms/plone-backend:[6.1.4-21](https://github.com/eea/plone-backend/releases/tag/6.1.4-21)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.8 ~ 13.9

* Change: Release - Restore subsite expansion adapter for subsite_logo_main
 [tedw87]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.8 ~ 13.9

* Change: Release - Restore subsite expansion adapter for subsite_logo_main
  [tedw87]


## [6.1.4-75](https://github.com/eea/ied-backend/releases/tag/6.1.4-75) - 2026-09-26T00:59:20Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-19 ~ 6.1.4-20 

##### eeacms/plone-backend:[6.1.4-20](https://github.com/eea/plone-backend/releases/tag/6.1.4-20)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.7 ~ 13.8

* Change: Add Subsite Behaviour, Expose main logo setting in Subsite REST response
 [tedw87]
* Feature: Add support for sort_on and sort_order through portal_actions
 [nileshgulia1]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.7 ~ 13.8

* Change: Add Subsite Behaviour, Expose main logo setting in Subsite REST response
  [tedw87]
* Feature: Add support for sort_on and sort_order through portal_actions
  [nileshgulia1]


## [6.1.4-74](https://github.com/eea/ied-backend/releases/tag/6.1.4-74) - 2026-09-18T14:51:36Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-18 ~ 6.1.4-19 

##### eeacms/plone-backend:[6.1.4-19](https://github.com/eea/plone-backend/releases/tag/6.1.4-19)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.4 ~ 6.5

* Fix: Load Publication type values in listing block selection criteria.
 Include an upgrade step to enable vocabulary fetching on existing sites.
 [refs #305522]


## [6.1.4-73](https://github.com/eea/ied-backend/releases/tag/6.1.4-73) - 2026-09-16T23:46:02Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-72](https://github.com/eea/ied-backend/releases/tag/6.1.4-72) - 2026-09-15T23:40:50Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-71](https://github.com/eea/ied-backend/releases/tag/6.1.4-71) - 2026-09-14T23:51:07Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-70](https://github.com/eea/ied-backend/releases/tag/6.1.4-70) - 2026-09-13T23:36:53Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-69](https://github.com/eea/ied-backend/releases/tag/6.1.4-69) - 2026-09-12T23:38:34Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-68](https://github.com/eea/ied-backend/releases/tag/6.1.4-68) - 2026-09-11T23:39:02Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-67](https://github.com/eea/ied-backend/releases/tag/6.1.4-67) - 2026-09-10T23:40:44Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-66](https://github.com/eea/ied-backend/releases/tag/6.1.4-66) - 2026-09-09T23:41:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-65](https://github.com/eea/ied-backend/releases/tag/6.1.4-65) - 2026-09-08T23:41:40Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-64](https://github.com/eea/ied-backend/releases/tag/6.1.4-64) - 2026-09-07T23:38:48Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-63](https://github.com/eea/ied-backend/releases/tag/6.1.4-63) - 2026-09-06T23:42:11Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-62](https://github.com/eea/ied-backend/releases/tag/6.1.4-62) - 2026-09-05T23:41:59Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-61](https://github.com/eea/ied-backend/releases/tag/6.1.4-61) - 2026-09-04T23:39:15Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-60](https://github.com/eea/ied-backend/releases/tag/6.1.4-60) - 2026-09-03T23:47:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-59](https://github.com/eea/ied-backend/releases/tag/6.1.4-59) - 2026-09-02T23:45:08Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-58](https://github.com/eea/ied-backend/releases/tag/6.1.4-58) - 2026-09-01T23:30:25Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-57](https://github.com/eea/ied-backend/releases/tag/6.1.4-57) - 2026-08-31T23:34:16Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-56](https://github.com/eea/ied-backend/releases/tag/6.1.4-56) - 2026-08-30T23:39:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-55](https://github.com/eea/ied-backend/releases/tag/6.1.4-55) - 2026-08-29T23:37:03Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-54](https://github.com/eea/ied-backend/releases/tag/6.1.4-54) - 2026-08-28T23:32:56Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-53](https://github.com/eea/ied-backend/releases/tag/6.1.4-53) - 2026-08-27T23:39:16Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-52](https://github.com/eea/ied-backend/releases/tag/6.1.4-52) - 2026-08-26T23:35:22Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-51](https://github.com/eea/ied-backend/releases/tag/6.1.4-51) - 2026-08-25T23:31:03Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-50](https://github.com/eea/ied-backend/releases/tag/6.1.4-50) - 2026-08-24T23:39:08Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-49](https://github.com/eea/ied-backend/releases/tag/6.1.4-49) - 2026-08-24T15:00:39Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-48](https://github.com/eea/ied-backend/releases/tag/6.1.4-48) - 2026-08-23T23:41:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-47](https://github.com/eea/ied-backend/releases/tag/6.1.4-47) - 2026-08-22T23:40:28Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-46](https://github.com/eea/ied-backend/releases/tag/6.1.4-46) - 2026-08-21T23:33:14Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-45](https://github.com/eea/ied-backend/releases/tag/6.1.4-45) - 2026-08-20T23:39:57Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-44](https://github.com/eea/ied-backend/releases/tag/6.1.4-44) - 2026-08-20T00:40:32Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]


## [6.1.4-43](https://github.com/eea/ied-backend/releases/tag/6.1.4-43) - 2026-08-08T00:57:34Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-15 ~ 6.1.4-16 

##### eeacms/plone-backend:[6.1.4-16](https://github.com/eea/plone-backend/releases/tag/6.1.4-16)
###### Internal

- fix: arm64 image builds on github actions - [Alin Voinea - [`35cd2ff`](https://github.com/eea/plone-backend/commit/35cd2ff11bafcc6b19b5fb2425903f94acbee89b)]


## [6.1.4-42](https://github.com/eea/ied-backend/releases/tag/6.1.4-42) - 2026-08-07T10:41:11Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-14 ~ 6.1.4-15 

##### eeacms/plone-backend:[6.1.4-15](https://github.com/eea/plone-backend/releases/tag/6.1.4-15)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.3 ~ 6.4

* Change: Release
 [dobri1408]


## [6.1.4-41](https://github.com/eea/ied-backend/releases/tag/6.1.4-41) - 2026-08-06T23:43:03Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-13 ~ 6.1.4-14 

##### eeacms/plone-backend:[6.1.4-14](https://github.com/eea/plone-backend/releases/tag/6.1.4-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.3 ~ 13.4

* Fix: Override ``@@download`` view to return 404 instead of TypeError (500)
 when the content type has no primary file field.
 [avoinea - refs #306552]


## [6.1.4-40](https://github.com/eea/ied-backend/releases/tag/6.1.4-40) - 2026-07-29T00:53:20Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-12 ~ 6.1.4-13 

##### eeacms/plone-backend:[6.1.4-13](https://github.com/eea/plone-backend/releases/tag/6.1.4-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.2 ~ 6.3

* Change: Fix publication_type taxonomy vocabulary - refs #305522
 [avoinea]


## [6.1.4-39](https://github.com/eea/ied-backend/releases/tag/6.1.4-39) - 2026-07-14T23:45:12Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-11 ~ 6.1.4-12 

##### eeacms/plone-backend:[6.1.4-12](https://github.com/eea/plone-backend/releases/tag/6.1.4-12)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.1 ~ 6.2

* Change: Replace the generated Publication type taxonomy field with the
 dedicated ``publication_type`` behavior and migrate its catalog and
 search configuration.
 [dobri1408]

### Internal

- fix: Add betterleaks github action - refs #304517 - [dobri1408 -  [`e1c4df6`](https://github.com/eea/ied-backend/commit/e1c4df6bfdbe8343db56ed7d07770533ee98293f)]

## [6.1.4-38](https://github.com/eea/ied-backend/releases/tag/6.1.4-38) - 2026-07-14T00:42:37Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-10 ~ 6.1.4-11 

##### eeacms/plone-backend:[6.1.4-11](https://github.com/eea/plone-backend/releases/tag/6.1.4-11)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.3 ~ 1.4

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.6 ~ 1.7

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.4 ~ 3.5

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.7 ~ 1.8

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.0 ~ 6.1

* Feature: Add the Publication type taxonomy, search configuration,
 content-type behavior activation and CSV content migration report.
 [refs #305522]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 4.0 ~ 4.1

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.4 ~ 8.5

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.3 ~ 1.4

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.1 ~ 3.2

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.2 ~ 13.3

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.5 ~ 1.6

* Change: fix: SonarQube report - refs #305404
 [avoinea]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.8 ~ 12.9

* Change: fix: SonarQube report - refs #305404
  [avoinea]

##### [eea.api.versions](https://github.com/eea/eea.api.versions/releases): 1.3 ~ 1.4

* Change: fix: SonarQube report - refs #305404
  [avoinea]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.4 ~ 2.5

* Change: fix: SonarQube report - refs #305404
  [avoinea]

##### [eea.progress.editing](https://github.com/eea/eea.progress.editing/releases): 3.1 ~ 3.2

* Change: fix: SonarQube report - refs #305404
  [avoinea]

##### [eea.progress.workflow](https://github.com/eea/eea.progress.workflow/releases): 3.2 ~ 3.3

* Change: fix: SonarQube report - refs #305404
  [avoinea]

##### [eea.stringinterp](https://github.com/eea/eea.stringinterp/releases): 1.2 ~ 1.3

* Change: fix: SonarQube report - refs #305404
  [avoinea]


## [6.1.4-37](https://github.com/eea/ied-backend/releases/tag/6.1.4-37) - 2026-07-11T00:40:21Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-9 ~ 6.1.4-10 

##### eeacms/plone-backend:[6.1.4-10](https://github.com/eea/plone-backend/releases/tag/6.1.4-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.1 ~ 13.2

* Fix: Delegate to collective.exportimport's image serializers when one of its
 export markers is present on the request.
 [claudiaifrim - refs #304938]


## [6.1.4-36](https://github.com/eea/ied-backend/releases/tag/6.1.4-36) - 2026-07-07T13:51:34Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-8 ~ 6.1.4-9 

##### eeacms/plone-backend:[6.1.4-9](https://github.com/eea/plone-backend/releases/tag/6.1.4-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.0 ~ 13.1

* Fix: Normalize internal backend URLs (e.g. backend:8080) saved in volto blocks
 by SSR to avoid broken links. Add unit tests for URL normalizer.
 [razvanMiu - refs #305419]


## [6.1.4-35](https://github.com/eea/ied-backend/releases/tag/6.1.4-35) - 2026-07-05T23:41:43Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-8 

##### eeacms/plone-backend:[6.1.4-8](https://github.com/eea/plone-backend/releases/tag/6.1.4-8)
###### Internal

- use postgres 14 - [valentinab25 - [`a94bc84`](https://github.com/eea/plone-backend/commit/a94bc84848c3928f235c3667030b8041a20a06be)]
##### eeacms/plone-backend:[6.1.4-7](https://github.com/eea/plone-backend/releases/tag/6.1.4-7)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.5 ~ 6.0

* Feature: Add IGeoCoverageField marker interface on geo_coverage field
 for scoped serializer adapter registration in eea.volto.policy
 [avoinea - refs #296992]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 3.0 ~ 4.0

* Feature: Add grouped geographic coverage helper methos
 [tedw87 - refs #296992]
* Change: Drop Python 2.7 and Plone 4 support.
 [avoinea - refs #296992]
* Fix: Replace lossy latin-1 encoding with explicit PATH_SEPARATOR stripping
 in taxonomy value normalization
 [avoinea - refs #296992]
* Feature: Add RAM caching (plone.memoize) to geotags, biotags and country
 mappings taxonomy parsing
 [avoinea - refs #296992]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.7 ~ 13.0

* Feature: Scope geo_coverage serializer to IGeoCoverageField marker interface
 instead of all JSON fields. Add eea.geolocation as explicit dependency.
 [avoinea - refs #296992]
* Feature: Serialize grouped geographic coverage
 [tedw87 - refs #296992]
##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

### Internal

- test: increase retrys on tests - [valentinab25 -  [`5e53467`](https://github.com/eea/ied-backend/commit/5e53467b006e39f568080da7ac1c2668c926c5c8)]

## [6.1.4-34](https://github.com/eea/ied-backend/releases/tag/6.1.4-34) - 2026-07-01T23:30:38Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-7 

##### eeacms/plone-backend:[6.1.4-7](https://github.com/eea/plone-backend/releases/tag/6.1.4-7)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.5 ~ 6.0

* Feature: Add IGeoCoverageField marker interface on geo_coverage field
 for scoped serializer adapter registration in eea.volto.policy
 [avoinea - refs #296992]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 3.0 ~ 4.0

* Feature: Add grouped geographic coverage helper methos
 [tedw87 - refs #296992]
* Change: Drop Python 2.7 and Plone 4 support.
 [avoinea - refs #296992]
* Fix: Replace lossy latin-1 encoding with explicit PATH_SEPARATOR stripping
 in taxonomy value normalization
 [avoinea - refs #296992]
* Feature: Add RAM caching (plone.memoize) to geotags, biotags and country
 mappings taxonomy parsing
 [avoinea - refs #296992]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.7 ~ 13.0

* Feature: Scope geo_coverage serializer to IGeoCoverageField marker interface
 instead of all JSON fields. Add eea.geolocation as explicit dependency.
 [avoinea - refs #296992]
* Feature: Serialize grouped geographic coverage
 [tedw87 - refs #296992]
##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

### Internal

- test: increase retrys on tests - [valentinab25 -  [`5e53467`](https://github.com/eea/ied-backend/commit/5e53467b006e39f568080da7ac1c2668c926c5c8)]

## [6.1.4-33](https://github.com/eea/ied-backend/releases/tag/6.1.4-33) - 2026-06-30T23:31:05Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-7 

##### eeacms/plone-backend:[6.1.4-7](https://github.com/eea/plone-backend/releases/tag/6.1.4-7)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.5 ~ 6.0

* Feature: Add IGeoCoverageField marker interface on geo_coverage field
 for scoped serializer adapter registration in eea.volto.policy
 [avoinea - refs #296992]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 3.0 ~ 4.0

* Feature: Add grouped geographic coverage helper methos
 [tedw87 - refs #296992]
* Change: Drop Python 2.7 and Plone 4 support.
 [avoinea - refs #296992]
* Fix: Replace lossy latin-1 encoding with explicit PATH_SEPARATOR stripping
 in taxonomy value normalization
 [avoinea - refs #296992]
* Feature: Add RAM caching (plone.memoize) to geotags, biotags and country
 mappings taxonomy parsing
 [avoinea - refs #296992]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.7 ~ 13.0

* Feature: Scope geo_coverage serializer to IGeoCoverageField marker interface
 instead of all JSON fields. Add eea.geolocation as explicit dependency.
 [avoinea - refs #296992]
* Feature: Serialize grouped geographic coverage
 [tedw87 - refs #296992]
##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

### Internal

- test: increase retrys on tests - [valentinab25 -  [`5e53467`](https://github.com/eea/ied-backend/commit/5e53467b006e39f568080da7ac1c2668c926c5c8)]

## [6.1.4-32](https://github.com/eea/ied-backend/releases/tag/6.1.4-32) - 2026-06-30T18:18:05Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-7 

##### eeacms/plone-backend:[6.1.4-7](https://github.com/eea/plone-backend/releases/tag/6.1.4-7)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.5 ~ 6.0

* Feature: Add IGeoCoverageField marker interface on geo_coverage field
 for scoped serializer adapter registration in eea.volto.policy
 [avoinea - refs #296992]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 3.0 ~ 4.0

* Feature: Add grouped geographic coverage helper methos
 [tedw87 - refs #296992]
* Change: Drop Python 2.7 and Plone 4 support.
 [avoinea - refs #296992]
* Fix: Replace lossy latin-1 encoding with explicit PATH_SEPARATOR stripping
 in taxonomy value normalization
 [avoinea - refs #296992]
* Feature: Add RAM caching (plone.memoize) to geotags, biotags and country
 mappings taxonomy parsing
 [avoinea - refs #296992]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.7 ~ 13.0

* Feature: Scope geo_coverage serializer to IGeoCoverageField marker interface
 instead of all JSON fields. Add eea.geolocation as explicit dependency.
 [avoinea - refs #296992]
* Feature: Serialize grouped geographic coverage
 [tedw87 - refs #296992]
##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

### Internal

- test: increase retrys on tests - [valentinab25 -  [`5e53467`](https://github.com/eea/ied-backend/commit/5e53467b006e39f568080da7ac1c2668c926c5c8)]

## [6.1.4-31](https://github.com/eea/ied-backend/releases/tag/6.1.4-31) - 2026-06-29T23:33:33Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-7 

##### eeacms/plone-backend:[6.1.4-7](https://github.com/eea/plone-backend/releases/tag/6.1.4-7)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.5 ~ 6.0

* Feature: Add IGeoCoverageField marker interface on geo_coverage field
 for scoped serializer adapter registration in eea.volto.policy
 [avoinea - refs #296992]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 3.0 ~ 4.0

* Feature: Add grouped geographic coverage helper methos
 [tedw87 - refs #296992]
* Change: Drop Python 2.7 and Plone 4 support.
 [avoinea - refs #296992]
* Fix: Replace lossy latin-1 encoding with explicit PATH_SEPARATOR stripping
 in taxonomy value normalization
 [avoinea - refs #296992]
* Feature: Add RAM caching (plone.memoize) to geotags, biotags and country
 mappings taxonomy parsing
 [avoinea - refs #296992]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.7 ~ 13.0

* Feature: Scope geo_coverage serializer to IGeoCoverageField marker interface
 instead of all JSON fields. Add eea.geolocation as explicit dependency.
 [avoinea - refs #296992]
* Feature: Serialize grouped geographic coverage
 [tedw87 - refs #296992]
##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-30](https://github.com/eea/ied-backend/releases/tag/6.1.4-30) - 2026-06-26T23:37:55Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-7 

##### eeacms/plone-backend:[6.1.4-7](https://github.com/eea/plone-backend/releases/tag/6.1.4-7)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.5 ~ 6.0

* Feature: Add IGeoCoverageField marker interface on geo_coverage field
 for scoped serializer adapter registration in eea.volto.policy
 [avoinea - refs #296992]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 3.0 ~ 4.0

* Feature: Add grouped geographic coverage helper methos
 [tedw87 - refs #296992]
* Change: Drop Python 2.7 and Plone 4 support.
 [avoinea - refs #296992]
* Fix: Replace lossy latin-1 encoding with explicit PATH_SEPARATOR stripping
 in taxonomy value normalization
 [avoinea - refs #296992]
* Feature: Add RAM caching (plone.memoize) to geotags, biotags and country
 mappings taxonomy parsing
 [avoinea - refs #296992]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.7 ~ 13.0

* Feature: Scope geo_coverage serializer to IGeoCoverageField marker interface
 instead of all JSON fields. Add eea.geolocation as explicit dependency.
 [avoinea - refs #296992]
* Feature: Serialize grouped geographic coverage
 [tedw87 - refs #296992]
##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-29](https://github.com/eea/ied-backend/releases/tag/6.1.4-29) - 2026-06-25T16:09:10Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-7 

##### eeacms/plone-backend:[6.1.4-7](https://github.com/eea/plone-backend/releases/tag/6.1.4-7)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.5 ~ 6.0

* Feature: Add IGeoCoverageField marker interface on geo_coverage field
 for scoped serializer adapter registration in eea.volto.policy
 [avoinea - refs #296992]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 3.0 ~ 4.0

* Feature: Add grouped geographic coverage helper methos
 [tedw87 - refs #296992]
* Change: Drop Python 2.7 and Plone 4 support.
 [avoinea - refs #296992]
* Fix: Replace lossy latin-1 encoding with explicit PATH_SEPARATOR stripping
 in taxonomy value normalization
 [avoinea - refs #296992]
* Feature: Add RAM caching (plone.memoize) to geotags, biotags and country
 mappings taxonomy parsing
 [avoinea - refs #296992]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.7 ~ 13.0

* Feature: Scope geo_coverage serializer to IGeoCoverageField marker interface
 instead of all JSON fields. Add eea.geolocation as explicit dependency.
 [avoinea - refs #296992]
* Feature: Serialize grouped geographic coverage
 [tedw87 - refs #296992]
##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-28](https://github.com/eea/ied-backend/releases/tag/6.1.4-28) - 2026-06-24T23:36:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-27](https://github.com/eea/ied-backend/releases/tag/6.1.4-27) - 2026-06-24T17:06:42Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-26](https://github.com/eea/ied-backend/releases/tag/6.1.4-26) - 2026-06-23T23:33:18Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-25](https://github.com/eea/ied-backend/releases/tag/6.1.4-25) - 2026-06-22T23:41:27Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-24](https://github.com/eea/ied-backend/releases/tag/6.1.4-24) - 2026-06-21T23:45:26Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-23](https://github.com/eea/ied-backend/releases/tag/6.1.4-23) - 2026-06-20T23:38:41Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-22](https://github.com/eea/ied-backend/releases/tag/6.1.4-22) - 2026-06-18T23:43:28Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-21](https://github.com/eea/ied-backend/releases/tag/6.1.4-21) - 2026-06-18T20:29:31Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-20](https://github.com/eea/ied-backend/releases/tag/6.1.4-20) - 2026-06-18T19:32:02Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-19](https://github.com/eea/ied-backend/releases/tag/6.1.4-19) - 2026-06-18T08:32:03Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-18](https://github.com/eea/ied-backend/releases/tag/6.1.4-18) - 2026-06-18T00:47:12Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-17](https://github.com/eea/ied-backend/releases/tag/6.1.4-17) - 2026-06-16T23:38:45Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-16](https://github.com/eea/ied-backend/releases/tag/6.1.4-16) - 2026-06-15T23:40:42Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-15](https://github.com/eea/ied-backend/releases/tag/6.1.4-15) - 2026-06-13T23:30:20Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-14](https://github.com/eea/ied-backend/releases/tag/6.1.4-14) - 2026-06-12T23:29:50Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-13](https://github.com/eea/ied-backend/releases/tag/6.1.4-13) - 2026-06-11T23:34:22Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-12](https://github.com/eea/ied-backend/releases/tag/6.1.4-12) - 2026-06-10T23:36:29Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-11](https://github.com/eea/ied-backend/releases/tag/6.1.4-11) - 2026-06-09T23:42:35Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-10](https://github.com/eea/ied-backend/releases/tag/6.1.4-10) - 2026-06-07T23:40:12Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]


## [6.1.4-9](https://github.com/eea/ied-backend/releases/tag/6.1.4-9) - 2026-06-06T23:39:52Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]


## [6.1.4-8](https://github.com/eea/ied-backend/releases/tag/6.1.4-8) - 2026-06-05T23:39:30Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]


## [6.1.4-7](https://github.com/eea/ied-backend/releases/tag/6.1.4-7) - 2026-06-04T23:35:12Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]


## [6.1.4-6](https://github.com/eea/ied-backend/releases/tag/6.1.4-6) - 2026-06-04T09:30:24Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]


## [6.1.4-5](https://github.com/eea/ied-backend/releases/tag/6.1.4-5) - 2026-05-27T00:39:53Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-4 

##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-4](https://github.com/eea/ied-backend/releases/tag/6.1.4-4) - 2026-05-22T00:08:06Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-2 ~ 6.1.4-3 

##### eeacms/plone-backend:[6.1.4-3](https://github.com/eea/plone-backend/releases/tag/6.1.4-3)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.4 ~ 12.6

* Fix: Restore Plone 5.2 / Plone 6 compatibility for Scripts/Styles viewlets
 (try scripts/styles modules, fall back to resource)
 [valipod]

* Fix: Point Scripts/Styles viewlets to their split modules (.scripts/.styles)
 [valipod]

###### Internal

- undo Release eea.volto.policy 12.5 - [valentinab25 - [`64cbda6`](https://github.com/eea/plone-backend/commit/64cbda678c004c2ed6a14b29fab9dc69b075d59f)]

### Dependency updates

##### [eea.progress.workflow](https://github.com/eea/eea.progress.workflow/releases): 3.1 ~ 3.2

* Change: Add integration tests for @workflow.progress REST API views
  [avoinea]


## [6.1.4-3](https://github.com/eea/ied-backend/releases/tag/6.1.4-3) - 2026-05-08T23:18:15Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.6 ~ 12.7

* Fix: list index out of range
  [avoinea - sentry #420262]


## [6.1.4-2](https://github.com/eea/ied-backend/releases/tag/6.1.4-2) - 2026-04-29T15:21:07Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-1 ~ 6.1.4-2 

##### eeacms/plone-backend:[6.1.4-2](https://github.com/eea/plone-backend/releases/tag/6.1.4-2)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.3 ~ 12.4

* Change: Cleanup printf - TeaserBlockSerializerBase._process_data called
 [avoinea]


## [6.1.4-1](https://github.com/eea/ied-backend/releases/tag/6.1.4-1) - 2026-04-29T08:50:27Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-21 ~ 6.1.4-1 

##### eeacms/plone-backend:[6.1.4-1](https://github.com/eea/plone-backend/releases/tag/6.1.4-1)
###### Plone

###### Upgrade 6.1.3 ~ 6.1.4 

* Plone [6.1.4](https://plone.org/download/releases/6.1.4)

###### Dependency updates

###### [eventlet](https://pypi.org/project/eventlet/#changelog): 0.40.3 ~ 0.41.0

###### [greenlet](https://pypi.org/project/greenlet/#changelog): 3.2.4 ~ 3.5.0

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0.post0 ~ 3.5.0

###### [odict](https://pypi.org/project/odict/#changelog): 1.9.0 ~ 2.0.0

###### [plumber](https://pypi.org/project/plumber/#changelog): 1.7 ~ 2.0.0

###### New packages

###### [authomatic](https://pypi.org/project/authomatic/#changelog): 1.3.0

###### [bda-cache](https://pypi.org/project/bda-cache/#changelog): 1.3.0

###### [hurry-filesize](https://pypi.org/project/hurry-filesize/#changelog): 0.9

###### [node-ext-ldap](https://pypi.org/project/node-ext-ldap/#changelog): 2.0.0

###### [node-ext-ugm](https://pypi.org/project/node-ext-ugm/#changelog): 2.0.0

###### [pyasn1](https://pypi.org/project/pyasn1/#changelog): 0.6.3

###### [pyyaml](https://pypi.org/project/pyyaml/#changelog): 6.0.3

###### [sentry-sdk](https://pypi.org/project/sentry-sdk/#changelog): 2.58.0

###### [yafowil-bootstrap](https://pypi.org/project/yafowil-bootstrap/#changelog): 2.0.0a2

###### [yafowil-plone](https://pypi.org/project/yafowil-plone/#changelog): 5.0.0

###### [yafowil-widget-array](https://pypi.org/project/yafowil-widget-array/#changelog): 1.8

###### [yafowil-widget-dict](https://pypi.org/project/yafowil-widget-dict/#changelog): 1.9

###### [yafowil-yaml](https://pypi.org/project/yafowil-yaml/#changelog): 2.1

###### [z3c-jbot](https://pypi.org/project/z3c-jbot/#changelog): 3.1

###### Removed packages

###### [Authomatic](https://pypi.org/project/Authomatic/#changelog): 1.3.0

###### [bda.cache](https://pypi.org/project/bda.cache/#changelog): 1.3.0

###### [five.globalrequest](https://pypi.org/project/five.globalrequest/#changelog): 99.1

###### [hurry.filesize](https://pypi.org/project/hurry.filesize/#changelog): 0.9

###### [node.ext.ldap](https://pypi.org/project/node.ext.ldap/#changelog): 1.2

###### [node.ext.ugm](https://pypi.org/project/node.ext.ugm/#changelog): 1.1

###### [plone.synchronize](https://pypi.org/project/plone.synchronize/#changelog): 1.0.4

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.45.0

###### [yafowil.bootstrap](https://pypi.org/project/yafowil.bootstrap/#changelog): 2.0.0a2

###### [yafowil.plone](https://pypi.org/project/yafowil.plone/#changelog): 5.0.0

###### [yafowil.widget.array](https://pypi.org/project/yafowil.widget.array/#changelog): 1.7

###### [yafowil.widget.dict](https://pypi.org/project/yafowil.widget.dict/#changelog): 1.8

###### [yafowil.yaml](https://pypi.org/project/yafowil.yaml/#changelog): 2.0

###### Internal

- Upgrade Plone backend to 6.1.4 (#13)

* Upgrade Plone backend to 6.1.4

* fix resolutionimpossible

* Upgrade picked pins

---------

Co-authored-by: Alin Voinea <contact@avoinea.com> - [Teodor Voicu - [`b931d07`](https://github.com/eea/plone-backend/commit/b931d07f32827423ddcd971d45579b8f931ccd77)]
- fix: tests - [Alin Voinea - [`29aa349`](https://github.com/eea/plone-backend/commit/29aa3491676062d1733d692dcd4c189aff5d37c0)]
- CHANGELOG.md - [valentinab25 - [`c956dcd`](https://github.com/eea/plone-backend/commit/c956dcdc2b2c4e16b7533164bca11c74cfa848f8)]
- chore: Fix calculate version, remove wrong docs - [valentinab25 - [`20d7419`](https://github.com/eea/plone-backend/commit/20d74190e6c9475c2529be39b1371e7b857d8979)]


## [6.1.3-59](https://github.com/eea/ied-backend/releases/tag/6.1.3-59) - 2026-04-22T00:12:07Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-20 ~ 6.1.3-21 

##### eeacms/plone-backend:[6.1.3-21](https://github.com/eea/plone-backend/releases/tag/6.1.3-21)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.2 ~ 12.3

* Change: Rename header settings control panel and add @layout-blocks-duplicates endpoint
 [razvanMiu]


## [6.1.3-58](https://github.com/eea/ied-backend/releases/tag/6.1.3-58) - 2026-04-18T00:17:40Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-19 ~ 6.1.3-20 

##### eeacms/plone-backend:[6.1.3-20](https://github.com/eea/plone-backend/releases/tag/6.1.3-20)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.1 ~ 12.2

* Change: update default registry
 [razvanMiu]


## [6.1.3-57](https://github.com/eea/ied-backend/releases/tag/6.1.3-57) - 2026-04-17T00:15:30Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-18 ~ 6.1.3-19 

##### eeacms/plone-backend:[6.1.3-19](https://github.com/eea/plone-backend/releases/tag/6.1.3-19)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.0 ~ 12.1

* Change: Change header defaults
 [razvanMiu]


## [6.1.3-56](https://github.com/eea/ied-backend/releases/tag/6.1.3-56) - 2026-04-16T00:20:39Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-17 ~ 6.1.3-18 

##### eeacms/plone-backend:[6.1.3-18](https://github.com/eea/plone-backend/releases/tag/6.1.3-18)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.4 ~ 5.5

* Change: Add unit tests for seq_strip and tuplize functions
 [avoinea]


## [6.1.3-55](https://github.com/eea/ied-backend/releases/tag/6.1.3-55) - 2026-04-15T00:20:36Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-16 ~ 6.1.3-17 

##### eeacms/plone-backend:[6.1.3-17](https://github.com/eea/plone-backend/releases/tag/6.1.3-17)
###### Dependency updates

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.3 ~ 3.4

* Change: Add unit tests for serializer blocks logic
 [avoinea]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.5 ~ 1.7

* Change: Add unit tests for isTrue function
 [avoinea]

* Change: Add unit tests for isTrue function
 [avoinea]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.7 ~ 2.8

* Change: feat: Add integration tests for @geolocation REST API views
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.3 ~ 8.4

* Change: Add integration tests for captchakey and CaptchaVerify
 [avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.4 ~ 12.0

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.5 ~ 12.6

* Change: Add unit tests for queryparser and queryfilter modules
  [avoinea]

##### [eea.api.versions](https://github.com/eea/eea.api.versions/releases): 1.2 ~ 1.3

* Change: Add integration tests for eea.versions REST API endpoint
  [avoinea]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.2 ~ 2.3

* Change: Add unit tests for utils, io_csv, and io_json modules
  [avoinea]

##### [eea.progress.editing](https://github.com/eea/eea.progress.editing/releases): 2.1 ~ 3.1

* Change: Add integration tests for @editing.progress REST API views
  [avoinea]

* Feature: Add support to enforce character limits in Section (Group) blocks
  [dobri1408 - refs #294806]


## [6.1.3-54](https://github.com/eea/ied-backend/releases/tag/6.1.3-54) - 2026-03-26T01:21:39Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-15 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]


## [6.1.3-53](https://github.com/eea/ied-backend/releases/tag/6.1.3-53) - 2026-03-07T01:09:34Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-14 ~ 6.1.3-15 

##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]


## [6.1.3-52](https://github.com/eea/ied-backend/releases/tag/6.1.3-52) - 2026-03-05T01:21:01Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-13 ~ 6.1.3-14 

##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]


## [6.1.3-51](https://github.com/eea/ied-backend/releases/tag/6.1.3-51) - 2026-03-02T15:48:21Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-13 

##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.7

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]
- chore: Don't count beta releases for auto release - [valentinab25 -  [`cddd221`](https://github.com/eea/ied-backend/commit/cddd221c95d13d2ac4bd640f80418ed64d47a8f8)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-03-02T00:26:33Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-13 

##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.7

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-28T00:20:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-13 

##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.7

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-27T00:24:42Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-13 

##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-26T00:19:24Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-13 

##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-25T01:05:28Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-13 

##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-24T00:22:40Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-23T00:20:44Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-22T00:19:26Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-21T00:24:25Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-20T00:19:37Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-18T00:24:02Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-17T00:19:50Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-16T00:21:45Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-15T00:21:10Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-14T00:19:44Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-13T00:21:10Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-12T00:19:07Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-11T00:21:10Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-09T00:22:55Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-08T00:19:22Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-](https://github.com/eea/ied-backend/releases/tag/6.1.3-) - 2026-02-06T00:59:38Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-12 

##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

#### New packages

##### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6

### Internal

- Add pas.plugins.eea dependency version 1.6 - [dobri1408 -  [`820f766`](https://github.com/eea/ied-backend/commit/820f76695ac2e4a9585269a871ca330a542cb6cc)]
- Update Dockerfile to install specific dependencies - [dobri1408 -  [`c6178b4`](https://github.com/eea/ied-backend/commit/c6178b44f9efa440418a8e5ab5fab3abb836799d)]
- Update pip install command for pas.plugins.eea - [dobri1408 -  [`9737749`](https://github.com/eea/ied-backend/commit/97377496d9d5fa42add629f8346b1f490715720e)]
- Fix installation command in Dockerfile - [dobri1408 -  [`cf86e67`](https://github.com/eea/ied-backend/commit/cf86e67b13af6f8c228b9922492c949c17d0c40f)]
- Remove installation of specific git dependency - [dobri1408 -  [`9ca842f`](https://github.com/eea/ied-backend/commit/9ca842f572705e4b194eea17a2ad63e9a781173f)]

## [6.1.3-50](https://github.com/eea/ied-backend/releases/tag/6.1.3-50) - 2026-01-28T14:20:52Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-10 ~ 6.1.3-11 

##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]

### Dependency updates

#### New packages

##### [eea.plotly](https://github.com/eea/eea.plotly): 2.2

### Internal

- Add eea.plotly to constraints - [Teodor -  [`9ca5cf0`](https://github.com/eea/ied-backend/commit/9ca5cf004884e292d5646c1829d0263e7929a346)]

## [6.1.3-48](https://github.com/eea/ied-backend/releases/tag/6.1.3-48) - 2025-12-30T00:18:54Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-10 

##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-47](https://github.com/eea/ied-backend/releases/tag/6.1.3-47) - 2025-12-29T00:20:49Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-10 

##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-46](https://github.com/eea/ied-backend/releases/tag/6.1.3-46) - 2025-12-28T00:17:40Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-10 

##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-45](https://github.com/eea/ied-backend/releases/tag/6.1.3-45) - 2025-12-27T00:17:51Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-10 

##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-44](https://github.com/eea/ied-backend/releases/tag/6.1.3-44) - 2025-12-26T00:16:46Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-10 

##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-43](https://github.com/eea/ied-backend/releases/tag/6.1.3-43) - 2025-12-25T00:17:18Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-10 

##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-42](https://github.com/eea/ied-backend/releases/tag/6.1.3-42) - 2025-12-24T00:19:09Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-10 

##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-41](https://github.com/eea/ied-backend/releases/tag/6.1.3-41) - 2025-12-23T00:54:28Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-10 

##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-40](https://github.com/eea/ied-backend/releases/tag/6.1.3-40) - 2025-12-22T10:15:47Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-9 

##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-39](https://github.com/eea/ied-backend/releases/tag/6.1.3-39) - 2025-12-22T01:10:41Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-8 

##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-38](https://github.com/eea/ied-backend/releases/tag/6.1.3-38) - 2025-12-21T00:18:17Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-37](https://github.com/eea/ied-backend/releases/tag/6.1.3-37) - 2025-12-20T00:18:12Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-36](https://github.com/eea/ied-backend/releases/tag/6.1.3-36) - 2025-12-18T00:17:56Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-35](https://github.com/eea/ied-backend/releases/tag/6.1.3-35) - 2025-12-17T00:17:37Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-34](https://github.com/eea/ied-backend/releases/tag/6.1.3-34) - 2025-12-16T00:19:04Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-33](https://github.com/eea/ied-backend/releases/tag/6.1.3-33) - 2025-12-15T00:21:04Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-32](https://github.com/eea/ied-backend/releases/tag/6.1.3-32) - 2025-12-14T00:19:43Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-31](https://github.com/eea/ied-backend/releases/tag/6.1.3-31) - 2025-12-13T00:18:30Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-30](https://github.com/eea/ied-backend/releases/tag/6.1.3-30) - 2025-12-12T00:18:23Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-29](https://github.com/eea/ied-backend/releases/tag/6.1.3-29) - 2025-12-11T00:19:25Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-28](https://github.com/eea/ied-backend/releases/tag/6.1.3-28) - 2025-12-09T00:20:35Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-27](https://github.com/eea/ied-backend/releases/tag/6.1.3-27) - 2025-12-08T00:21:15Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-26](https://github.com/eea/ied-backend/releases/tag/6.1.3-26) - 2025-12-07T00:18:00Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-25](https://github.com/eea/ied-backend/releases/tag/6.1.3-25) - 2025-12-06T00:18:05Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-24](https://github.com/eea/ied-backend/releases/tag/6.1.3-24) - 2025-12-05T00:19:07Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-23](https://github.com/eea/ied-backend/releases/tag/6.1.3-23) - 2025-12-04T18:49:24Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-22](https://github.com/eea/ied-backend/releases/tag/6.1.3-22) - 2025-12-04T17:12:55Z

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]
- Remove eea.volto.policy installation from Dockerfile

Removed installation of eea.volto.policy from GitHub. - [dobri1408 -  [`cb09afd`](https://github.com/eea/ied-backend/commit/cb09afde94cb49c0ac54bc46b9d9e42deb1034cc)]

## [6.1.3-1](https://github.com/eea/ied-backend/releases/tag/6.1.3-1) - 2025-12-03T00:19:29Z

### Internal

- update tests - [vladcalin-edw -  [`66ad14e`](https://github.com/eea/ied-backend/commit/66ad14ee02c2292608e955c68f7b7f1f84a7922e)]
- Add inituser credentials setup in Dockerfile

Add initialization user credentials to Dockerfile. - [dobri1408 -  [`9726fc1`](https://github.com/eea/ied-backend/commit/9726fc1469cc5229531cb5b68a6f2c2b5f2a7350)]
- Merge branch 'master' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`1039e0e`](https://github.com/eea/ied-backend/commit/1039e0e99ac5a74ab2a6c2a5fa7c43a148363641)]
- Merge branch 'update-plone-6.1.3-tests' of github.com:eea/ied-backend into update-plone-6.1.3-tests - [vladcalin-edw -  [`04574e0`](https://github.com/eea/ied-backend/commit/04574e0456edba49d106410ce63dc8af34b5ccf9)]
- updated tests - [vladcalin-edw -  [`d190e8a`](https://github.com/eea/ied-backend/commit/d190e8a2537b93a682484e4f171ece3238df6a4e)]

## [6.0.15-96](https://github.com/eea/ied-backend/releases/tag/6.0.15-96) - 2025-10-25T00:09:21Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-20 ~ 6.0.15-21 

##### eeacms/plone-backend:[6.0.15-21](https://github.com/eea/plone-backend/releases/tag/6.0.15-21)
###### Dependency updates

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.1 ~ 8.2

* Change: Fix: use plone.volto:default profile instead of default-homepage
 [nileshgulia1]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.0 ~ 9.1

* Fix: tests for Plone 5
 [ichim-david - refs #292589]


## [6.0.15-95](https://github.com/eea/ied-backend/releases/tag/6.0.15-95) - 2025-10-23T23:56:59Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-19 ~ 6.0.15-20 

##### eeacms/plone-backend:[6.0.15-20](https://github.com/eea/plone-backend/releases/tag/6.0.15-20)
###### Internal

- fix: security CVE vulnerability on lib2xml - [nileshgulia1 - [`f7b734c`](https://github.com/eea/plone-backend/commit/f7b734c11b574ee0018c26864e4ce5e44001eb89)]


## [6.0.15-94](https://github.com/eea/ied-backend/releases/tag/6.0.15-94) - 2025-10-08T17:09:09Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-18 ~ 6.0.15-19 

##### eeacms/plone-backend:[6.0.15-19](https://github.com/eea/plone-backend/releases/tag/6.0.15-19)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.4 ~ 9.0

* Fix: teaser block serializer to not clear href for non-http urls
 [ichim-david - refs #292589]
* Breaking: drop testing for Plone 5 that used plone.restapi 8.x
 Version 8 was deprecated in 2023
 [ichim-david - refs #292589]


## [6.0.15-93](https://github.com/eea/ied-backend/releases/tag/6.0.15-93) - 2025-09-13T23:14:32Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-92](https://github.com/eea/ied-backend/releases/tag/6.0.15-92) - 2025-09-12T23:14:31Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-91](https://github.com/eea/ied-backend/releases/tag/6.0.15-91) - 2025-09-11T23:15:59Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-90](https://github.com/eea/ied-backend/releases/tag/6.0.15-90) - 2025-09-10T23:15:21Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-89](https://github.com/eea/ied-backend/releases/tag/6.0.15-89) - 2025-09-09T23:15:06Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-88](https://github.com/eea/ied-backend/releases/tag/6.0.15-88) - 2025-09-08T23:15:43Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-87](https://github.com/eea/ied-backend/releases/tag/6.0.15-87) - 2025-09-07T23:14:42Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-86](https://github.com/eea/ied-backend/releases/tag/6.0.15-86) - 2025-09-06T23:15:33Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-85](https://github.com/eea/ied-backend/releases/tag/6.0.15-85) - 2025-09-05T23:14:01Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-84](https://github.com/eea/ied-backend/releases/tag/6.0.15-84) - 2025-09-04T23:14:56Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-83](https://github.com/eea/ied-backend/releases/tag/6.0.15-83) - 2025-09-03T23:15:31Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-82](https://github.com/eea/ied-backend/releases/tag/6.0.15-82) - 2025-09-02T23:16:17Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-81](https://github.com/eea/ied-backend/releases/tag/6.0.15-81) - 2025-09-01T23:15:14Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-80](https://github.com/eea/ied-backend/releases/tag/6.0.15-80) - 2025-08-31T23:16:17Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-79](https://github.com/eea/ied-backend/releases/tag/6.0.15-79) - 2025-08-30T23:15:41Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-78](https://github.com/eea/ied-backend/releases/tag/6.0.15-78) - 2025-08-29T23:15:24Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-77](https://github.com/eea/ied-backend/releases/tag/6.0.15-77) - 2025-08-28T23:15:00Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-76](https://github.com/eea/ied-backend/releases/tag/6.0.15-76) - 2025-08-28T09:48:15Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-75](https://github.com/eea/ied-backend/releases/tag/6.0.15-75) - 2025-08-27T23:13:22Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-74](https://github.com/eea/ied-backend/releases/tag/6.0.15-74) - 2025-08-27T15:38:11Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-73](https://github.com/eea/ied-backend/releases/tag/6.0.15-73) - 2025-08-27T14:57:31Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-72](https://github.com/eea/ied-backend/releases/tag/6.0.15-72) - 2025-08-26T23:15:31Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-71](https://github.com/eea/ied-backend/releases/tag/6.0.15-71) - 2025-08-25T23:15:02Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-70](https://github.com/eea/ied-backend/releases/tag/6.0.15-70) - 2025-08-24T23:14:55Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-69](https://github.com/eea/ied-backend/releases/tag/6.0.15-69) - 2025-08-23T23:14:35Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-68](https://github.com/eea/ied-backend/releases/tag/6.0.15-68) - 2025-08-22T23:14:42Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-67](https://github.com/eea/ied-backend/releases/tag/6.0.15-67) - 2025-08-21T23:13:46Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-66](https://github.com/eea/ied-backend/releases/tag/6.0.15-66) - 2025-08-20T23:45:44Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]
##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-65](https://github.com/eea/ied-backend/releases/tag/6.0.15-65) - 2025-08-20T16:56:37Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-17 

##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-64](https://github.com/eea/ied-backend/releases/tag/6.0.15-64) - 2025-08-20T16:16:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-17 

##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]


## [6.0.15-63](https://github.com/eea/ied-backend/releases/tag/6.0.15-63) - 2025-08-13T23:13:47Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-16 

##### eeacms/plone-backend:[6.0.15-16](https://github.com/eea/plone-backend/releases/tag/6.0.15-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.1 ~ 8.2

* Change: Release with an older python 3 version
 [valentinab25]
##### eeacms/plone-backend:[6.0.15-15](https://github.com/eea/plone-backend/releases/tag/6.0.15-15)
###### Internal

- the username is not eeacms - [valentinab25 - [`38093a9`](https://github.com/eea/plone-backend/commit/38093a9f5222ec3642c79fb65ebf12e836da7009)]
##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]
##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-62](https://github.com/eea/ied-backend/releases/tag/6.0.15-62) - 2025-08-12T23:14:00Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-16 

##### eeacms/plone-backend:[6.0.15-16](https://github.com/eea/plone-backend/releases/tag/6.0.15-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.1 ~ 8.2

* Change: Release with an older python 3 version
 [valentinab25]
##### eeacms/plone-backend:[6.0.15-15](https://github.com/eea/plone-backend/releases/tag/6.0.15-15)
###### Internal

- the username is not eeacms - [valentinab25 - [`38093a9`](https://github.com/eea/plone-backend/commit/38093a9f5222ec3642c79fb65ebf12e836da7009)]
##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]
##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-61](https://github.com/eea/ied-backend/releases/tag/6.0.15-61) - 2025-08-11T23:44:59Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-16 

##### eeacms/plone-backend:[6.0.15-16](https://github.com/eea/plone-backend/releases/tag/6.0.15-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.1 ~ 8.2

* Change: Release with an older python 3 version
 [valentinab25]
##### eeacms/plone-backend:[6.0.15-15](https://github.com/eea/plone-backend/releases/tag/6.0.15-15)
###### Internal

- the username is not eeacms - [valentinab25 - [`38093a9`](https://github.com/eea/plone-backend/commit/38093a9f5222ec3642c79fb65ebf12e836da7009)]
##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]
##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-60](https://github.com/eea/ied-backend/releases/tag/6.0.15-60) - 2025-08-10T23:14:12Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-15 

##### eeacms/plone-backend:[6.0.15-15](https://github.com/eea/plone-backend/releases/tag/6.0.15-15)
###### Internal

- the username is not eeacms - [valentinab25 - [`38093a9`](https://github.com/eea/plone-backend/commit/38093a9f5222ec3642c79fb65ebf12e836da7009)]
##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]
##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-59](https://github.com/eea/ied-backend/releases/tag/6.0.15-59) - 2025-08-09T23:13:42Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-15 

##### eeacms/plone-backend:[6.0.15-15](https://github.com/eea/plone-backend/releases/tag/6.0.15-15)
###### Internal

- the username is not eeacms - [valentinab25 - [`38093a9`](https://github.com/eea/plone-backend/commit/38093a9f5222ec3642c79fb65ebf12e836da7009)]
##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]
##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-58](https://github.com/eea/ied-backend/releases/tag/6.0.15-58) - 2025-08-08T23:13:30Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-15 

##### eeacms/plone-backend:[6.0.15-15](https://github.com/eea/plone-backend/releases/tag/6.0.15-15)
###### Internal

- the username is not eeacms - [valentinab25 - [`38093a9`](https://github.com/eea/plone-backend/commit/38093a9f5222ec3642c79fb65ebf12e836da7009)]
##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]
##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-57](https://github.com/eea/ied-backend/releases/tag/6.0.15-57) - 2025-08-07T23:15:38Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-15 

##### eeacms/plone-backend:[6.0.15-15](https://github.com/eea/plone-backend/releases/tag/6.0.15-15)
###### Internal

- the username is not eeacms - [valentinab25 - [`38093a9`](https://github.com/eea/plone-backend/commit/38093a9f5222ec3642c79fb65ebf12e836da7009)]
##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]
##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-56](https://github.com/eea/ied-backend/releases/tag/6.0.15-56) - 2025-08-06T23:13:55Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-15 

##### eeacms/plone-backend:[6.0.15-15](https://github.com/eea/plone-backend/releases/tag/6.0.15-15)
###### Internal

- the username is not eeacms - [valentinab25 - [`38093a9`](https://github.com/eea/plone-backend/commit/38093a9f5222ec3642c79fb65ebf12e836da7009)]
##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]
##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-55](https://github.com/eea/ied-backend/releases/tag/6.0.15-55) - 2025-08-05T23:47:02Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-15 

##### eeacms/plone-backend:[6.0.15-15](https://github.com/eea/plone-backend/releases/tag/6.0.15-15)
###### Internal

- the username is not eeacms - [valentinab25 - [`38093a9`](https://github.com/eea/plone-backend/commit/38093a9f5222ec3642c79fb65ebf12e836da7009)]
##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]
##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-54](https://github.com/eea/ied-backend/releases/tag/6.0.15-54) - 2025-08-05T08:49:55Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-14 

##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]
##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-53](https://github.com/eea/ied-backend/releases/tag/6.0.15-53) - 2025-08-04T23:14:21Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-13 

##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-52](https://github.com/eea/ied-backend/releases/tag/6.0.15-52) - 2025-08-04T09:52:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-13 

##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-51](https://github.com/eea/ied-backend/releases/tag/6.0.15-51) - 2025-08-03T23:13:08Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-13 

##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-50](https://github.com/eea/ied-backend/releases/tag/6.0.15-50) - 2025-08-02T23:13:32Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-13 

##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-49](https://github.com/eea/ied-backend/releases/tag/6.0.15-49) - 2025-08-01T23:51:46Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-13 

##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]


## [6.0.15-48](https://github.com/eea/ied-backend/releases/tag/6.0.15-48) - 2025-07-24T23:13:36Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-11 ~ 6.0.15-12 

##### eeacms/plone-backend:[6.0.15-12](https://github.com/eea/plone-backend/releases/tag/6.0.15-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.4 ~ 1.5

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]
- Update Dockerfile - [dobri1408 -  [`f2a1a64`](https://github.com/eea/ied-backend/commit/f2a1a641684c18cb4b3f17d1d9941f21dec6e8ff)]
- Update Dockerfile - [dobri1408 -  [`568510f`](https://github.com/eea/ied-backend/commit/568510f2a17b8460a7cdb3cffd6c72e7590a492d)]

## [6.0.15-47](https://github.com/eea/ied-backend/releases/tag/6.0.15-47) - 2025-07-23T23:42:07Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-11 ~ 6.0.15-12 

##### eeacms/plone-backend:[6.0.15-12](https://github.com/eea/plone-backend/releases/tag/6.0.15-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.4 ~ 1.5

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]
- Update Dockerfile - [dobri1408 -  [`f2a1a64`](https://github.com/eea/ied-backend/commit/f2a1a641684c18cb4b3f17d1d9941f21dec6e8ff)]
- Update Dockerfile - [dobri1408 -  [`568510f`](https://github.com/eea/ied-backend/commit/568510f2a17b8460a7cdb3cffd6c72e7590a492d)]

## [6.0.15-46](https://github.com/eea/ied-backend/releases/tag/6.0.15-46) - 2025-07-22T23:15:03Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]
- Update Dockerfile - [dobri1408 -  [`f2a1a64`](https://github.com/eea/ied-backend/commit/f2a1a641684c18cb4b3f17d1d9941f21dec6e8ff)]
- Update Dockerfile - [dobri1408 -  [`568510f`](https://github.com/eea/ied-backend/commit/568510f2a17b8460a7cdb3cffd6c72e7590a492d)]

## [6.0.15-45](https://github.com/eea/ied-backend/releases/tag/6.0.15-45) - 2025-07-21T23:14:28Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]
- Update Dockerfile - [dobri1408 -  [`f2a1a64`](https://github.com/eea/ied-backend/commit/f2a1a641684c18cb4b3f17d1d9941f21dec6e8ff)]
- Update Dockerfile - [dobri1408 -  [`568510f`](https://github.com/eea/ied-backend/commit/568510f2a17b8460a7cdb3cffd6c72e7590a492d)]

## [6.0.15-44](https://github.com/eea/ied-backend/releases/tag/6.0.15-44) - 2025-07-20T23:14:09Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]
- Update Dockerfile - [dobri1408 -  [`f2a1a64`](https://github.com/eea/ied-backend/commit/f2a1a641684c18cb4b3f17d1d9941f21dec6e8ff)]
- Update Dockerfile - [dobri1408 -  [`568510f`](https://github.com/eea/ied-backend/commit/568510f2a17b8460a7cdb3cffd6c72e7590a492d)]

## [6.0.15-43](https://github.com/eea/ied-backend/releases/tag/6.0.15-43) - 2025-07-19T23:15:27Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]
- Update Dockerfile - [dobri1408 -  [`f2a1a64`](https://github.com/eea/ied-backend/commit/f2a1a641684c18cb4b3f17d1d9941f21dec6e8ff)]
- Update Dockerfile - [dobri1408 -  [`568510f`](https://github.com/eea/ied-backend/commit/568510f2a17b8460a7cdb3cffd6c72e7590a492d)]

## [6.0.15-42](https://github.com/eea/ied-backend/releases/tag/6.0.15-42) - 2025-07-18T23:14:42Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]
- Update Dockerfile - [dobri1408 -  [`f2a1a64`](https://github.com/eea/ied-backend/commit/f2a1a641684c18cb4b3f17d1d9941f21dec6e8ff)]
- Update Dockerfile - [dobri1408 -  [`568510f`](https://github.com/eea/ied-backend/commit/568510f2a17b8460a7cdb3cffd6c72e7590a492d)]

## [6.0.15-41](https://github.com/eea/ied-backend/releases/tag/6.0.15-41) - 2025-07-16T23:14:55Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]
- Update Dockerfile - [dobri1408 -  [`f2a1a64`](https://github.com/eea/ied-backend/commit/f2a1a641684c18cb4b3f17d1d9941f21dec6e8ff)]
- Update Dockerfile - [dobri1408 -  [`568510f`](https://github.com/eea/ied-backend/commit/568510f2a17b8460a7cdb3cffd6c72e7590a492d)]

## [6.0.15-40](https://github.com/eea/ied-backend/releases/tag/6.0.15-40) - 2025-07-15T23:15:00Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]
- Update Dockerfile - [dobri1408 -  [`f2a1a64`](https://github.com/eea/ied-backend/commit/f2a1a641684c18cb4b3f17d1d9941f21dec6e8ff)]
- Update Dockerfile - [dobri1408 -  [`568510f`](https://github.com/eea/ied-backend/commit/568510f2a17b8460a7cdb3cffd6c72e7590a492d)]

## [6.0.15-38](https://github.com/eea/ied-backend/releases/tag/6.0.15-38) - 2025-07-14T23:13:05Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-37](https://github.com/eea/ied-backend/releases/tag/6.0.15-37) - 2025-07-13T23:13:41Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-36](https://github.com/eea/ied-backend/releases/tag/6.0.15-36) - 2025-07-12T23:15:12Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-35](https://github.com/eea/ied-backend/releases/tag/6.0.15-35) - 2025-07-11T23:14:11Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-34](https://github.com/eea/ied-backend/releases/tag/6.0.15-34) - 2025-07-10T23:13:31Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-33](https://github.com/eea/ied-backend/releases/tag/6.0.15-33) - 2025-07-09T23:13:27Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-32](https://github.com/eea/ied-backend/releases/tag/6.0.15-32) - 2025-07-08T23:13:35Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-31](https://github.com/eea/ied-backend/releases/tag/6.0.15-31) - 2025-07-07T23:13:06Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-30](https://github.com/eea/ied-backend/releases/tag/6.0.15-30) - 2025-07-06T23:13:34Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-29](https://github.com/eea/ied-backend/releases/tag/6.0.15-29) - 2025-07-05T23:13:21Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-28](https://github.com/eea/ied-backend/releases/tag/6.0.15-28) - 2025-07-04T23:14:42Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-27](https://github.com/eea/ied-backend/releases/tag/6.0.15-27) - 2025-07-03T23:15:18Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-26](https://github.com/eea/ied-backend/releases/tag/6.0.15-26) - 2025-07-01T23:12:55Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-25](https://github.com/eea/ied-backend/releases/tag/6.0.15-25) - 2025-06-30T23:13:07Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-24](https://github.com/eea/ied-backend/releases/tag/6.0.15-24) - 2025-06-29T23:13:46Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-23](https://github.com/eea/ied-backend/releases/tag/6.0.15-23) - 2025-06-28T23:13:50Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-22](https://github.com/eea/ied-backend/releases/tag/6.0.15-22) - 2025-06-27T23:13:37Z

### Internal

- Update Dockerfile - [dobri1408 -  [`8b2d337`](https://github.com/eea/ied-backend/commit/8b2d33764bfa5e9ee908dea211e53541c6fc2cb3)]

## [6.0.15-21](https://github.com/eea/ied-backend/releases/tag/6.0.15-21) - 2025-06-19T23:12:48Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-20](https://github.com/eea/ied-backend/releases/tag/6.0.15-20) - 2025-06-18T23:12:20Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-19](https://github.com/eea/ied-backend/releases/tag/6.0.15-19) - 2025-06-17T23:11:44Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-18](https://github.com/eea/ied-backend/releases/tag/6.0.15-18) - 2025-06-17T20:54:36Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-17](https://github.com/eea/ied-backend/releases/tag/6.0.15-17) - 2025-06-16T23:12:38Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-16](https://github.com/eea/ied-backend/releases/tag/6.0.15-16) - 2025-06-15T23:12:54Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-15](https://github.com/eea/ied-backend/releases/tag/6.0.15-15) - 2025-06-14T23:13:17Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-14](https://github.com/eea/ied-backend/releases/tag/6.0.15-14) - 2025-06-13T23:12:54Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-13](https://github.com/eea/ied-backend/releases/tag/6.0.15-13) - 2025-06-12T23:12:41Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-12](https://github.com/eea/ied-backend/releases/tag/6.0.15-12) - 2025-06-11T23:12:24Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-11](https://github.com/eea/ied-backend/releases/tag/6.0.15-11) - 2025-06-11T18:32:10Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-10](https://github.com/eea/ied-backend/releases/tag/6.0.15-10) - 2025-06-03T23:11:42Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-9 ~ 6.0.15-10 

##### eeacms/plone-backend:[6.0.15-10](https://github.com/eea/plone-backend/releases/tag/6.0.15-10)
###### Dependency updates

###### Downgrades 

###### [collective.regenv](https://pypi.org/project/collective.regenv/#changelog): 1.0.1dev2 ~ 1.0.0

###### New packages

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel): 1.1

###### Internal

- Release eea.api.controlpanel 1.1. Revert collective.regenv to 1.0.0 - [Alin Voinea - [`4c4ecdd`](https://github.com/eea/plone-backend/commit/4c4ecddf5d188f38267a97886d4b9004568bebf4)]


## [6.0.15-9](https://github.com/eea/ied-backend/releases/tag/6.0.15-9) - 2025-06-03T14:28:08Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-9 ~ 6.0.15-10 

##### eeacms/plone-backend:[6.0.15-10](https://github.com/eea/plone-backend/releases/tag/6.0.15-10)
###### Dependency updates

###### Downgrades 

###### [collective.regenv](https://pypi.org/project/collective.regenv/#changelog): 1.0.1dev2 ~ 1.0.0

###### New packages

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel): 1.1

###### Internal

- Release eea.api.controlpanel 1.1. Revert collective.regenv to 1.0.0 - [Alin Voinea - [`4c4ecdd`](https://github.com/eea/plone-backend/commit/4c4ecddf5d188f38267a97886d4b9004568bebf4)]


## [6.0.15-8](https://github.com/eea/ied-backend/releases/tag/6.0.15-8) - 2025-05-28T14:07:04Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-8 ~ 6.0.15-9 

##### eeacms/plone-backend:[6.0.15-9](https://github.com/eea/plone-backend/releases/tag/6.0.15-9)
###### Internal

- chore: [JENKINS] remove debug - [valentinab25 - [`120747d`](https://github.com/eea/plone-backend/commit/120747d888aafb924da8483e0e7d86b97bdd3802)]

### Internal

- Update run.sh - [Silviu -  [`72579e1`](https://github.com/eea/ied-backend/commit/72579e11fb2889ee16e06fcda461e643d95f3efb)]

## [6.0.15-7](https://github.com/eea/ied-backend/releases/tag/6.0.15-7) - 2025-05-21T13:59:42Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-7 ~ 6.0.15-8 

##### eeacms/plone-backend:[6.0.15-8](https://github.com/eea/plone-backend/releases/tag/6.0.15-8)
###### Dependency updates

###### [collective.regenv](https://pypi.org/project/collective.regenv/#changelog): 1.0.0 ~ 1.0.1dev2

###### Internal

- Release collective.regenv 1.0.1dev2 - [Alin Voinea - [`32572dd`](https://github.com/eea/plone-backend/commit/32572dd4a4f259dcbefc0159f73ddc19232fd755)]


## [6.0.15-6](https://github.com/eea/ied-backend/releases/tag/6.0.15-6) - 2025-04-30T23:52:09Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-6 ~ 6.0.15-7 

##### eeacms/plone-backend:[6.0.15-7](https://github.com/eea/plone-backend/releases/tag/6.0.15-7)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.1 ~ 5.3

* Bug fix: Fix creators_fullname and contributors_fullname metadata
 [avoinea - refs #284007]

* Feature: Expose creators_fullname and contributors_fullname as read-only metadata
 [tedw87 - refs #284007]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.1 ~ 7.2

* Feature: Add email field to Users vocabulary
 [tedw87 - refs #274362]


## [6.0.15-5](https://github.com/eea/ied-backend/releases/tag/6.0.15-5) - 2025-04-28T16:17:51Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-4 ~ 6.0.15-6 

##### eeacms/plone-backend:[6.0.15-6](https://github.com/eea/plone-backend/releases/tag/6.0.15-6)
###### Internal

- Update release_arm64.yml - [Eduard Fironda - [`3d9a41f`](https://github.com/eea/plone-backend/commit/3d9a41fb0bcb6d10528b0b3f3a6d967544ab5214)]
##### eeacms/plone-backend:[6.0.15-5](https://github.com/eea/plone-backend/releases/tag/6.0.15-5)
###### Internal

- Release plone.restapi 9.13.5 - refs #287071 - [Alin Voinea - [`8f7b0c9`](https://github.com/eea/plone-backend/commit/8f7b0c9331c1a792cd248c8fd940b7f654909d44)]


## [6.0.15-4](https://github.com/eea/ied-backend/releases/tag/6.0.15-4) - 2025-04-25T14:22:21Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-3 ~ 6.0.15-4 

##### eeacms/plone-backend:[6.0.15-4](https://github.com/eea/plone-backend/releases/tag/6.0.15-4)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.3 ~ 1.4


## [6.0.15-3](https://github.com/eea/ied-backend/releases/tag/6.0.15-3) - 2025-04-13T23:49:27Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-2 ~ 6.0.15-3 

##### eeacms/plone-backend:[6.0.15-3](https://github.com/eea/plone-backend/releases/tag/6.0.15-3)
###### Dependency updates

###### New packages

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3

###### Internal

- Release pas.plugins.authomatic 2.0.0rc3 - [alin - [`6c9e42b`](https://github.com/eea/plone-backend/commit/6c9e42b009bbf8cf008030023dbeee56ff9e1ebe)]


## [6.0.15-2](https://github.com/eea/ied-backend/releases/tag/6.0.15-2) - 2025-04-11T17:01:33Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-1 ~ 6.0.15-2 

##### eeacms/plone-backend:[6.0.15-2](https://github.com/eea/plone-backend/releases/tag/6.0.15-2)
###### Dependency updates

###### Removed packages

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc2

###### Internal

- fix: TypeError: argument of type 'bool' is not iterable - refs #286733 - [Alin Voinea - [`0909018`](https://github.com/eea/plone-backend/commit/09090185584cff84b646564b5913d8608e0716f9)]


## [6.0.15-1](https://github.com/eea/ied-backend/releases/tag/6.0.15-1) - 2025-04-09T16:13:00Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.14-1 ~ 6.0.15-1 

##### eeacms/plone-backend:[6.0.15-1](https://github.com/eea/plone-backend/releases/tag/6.0.15-1)
###### Plone

###### Upgrade 6.0.14 ~ 6.0.15 

* Plone [6.0.15](https://plone.org/download/releases/6.0.15)
* Plone [6.0.15rc2](https://plone.org/download/releases/6.0.15rc2)
* Plone [6.0.15rc1](https://plone.org/download/releases/6.0.15rc1)

###### Dependency updates

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 1.4.0 ~ 2.0.0rc2

###### Internal

- Release Plone 6.0.15 - [Alin Voinea - [`f94d45e`](https://github.com/eea/plone-backend/commit/f94d45e833b9c204eb8654429dc0177ef9029584)]


## [6.0.14-1](https://github.com/eea/ied-backend/releases/tag/6.0.14-1) - 2025-04-09T13:48:04Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.13-20 ~ 6.0.14-1 

##### eeacms/plone-backend:[6.0.14-1](https://github.com/eea/plone-backend/releases/tag/6.0.14-1)
###### Plone

###### Upgrade 6.0.13 ~ 6.0.14 

* Plone [6.0.14](https://plone.org/download/releases/6.0.14)

###### Dependency updates

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.1 ~ 6.0.2

###### [elastic-transport](https://pypi.org/project/elastic-transport/#changelog): 8.15.0 ~ 8.17.1

###### [elasticsearch](https://pypi.org/project/elasticsearch/#changelog): 8.15.1 ~ 8.17.2

###### [eventlet](https://pypi.org/project/eventlet/#changelog): 0.37.0 ~ 0.39.1

###### [pyasn1-modules](https://pypi.org/project/pyasn1-modules/#changelog): 0.4.1 ~ 0.4.2

###### Internal

- Build and Push ARM Docker Image with GitHub Actions - [Eddie - [`b702fe9`](https://github.com/eea/plone-backend/commit/b702fe94ebc1a8371fc7f5bd045346987eaba225)]
- fix indentation - [Eddie - [`7d0f8ba`](https://github.com/eea/plone-backend/commit/7d0f8ba34a85f5b66c460c8148ad7158d9296c83)]
- Release plone-backend 6.0.14 - [Alin Voinea - [`f4fcf2f`](https://github.com/eea/plone-backend/commit/f4fcf2fc6d6495508c6bc7a8c9d2d3c8295fff70)]


## [6.0.13-2](https://github.com/eea/ied-backend/releases/tag/6.0.13-2) - 2025-04-01T23:51:24Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.13-19 ~ 6.0.13-20 

##### eeacms/plone-backend:[6.0.13-20](https://github.com/eea/plone-backend/releases/tag/6.0.13-20)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.0 ~ 7.1

* Change: Make upgrade step for svg update more efficent - refs #276995
 [avoinea]


## [6.0.13-1](https://github.com/eea/ied-backend/releases/tag/6.0.13-1) - 2025-03-13T00:58:46Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.13-16 ~ 6.0.13-19 

##### eeacms/plone-backend:[6.0.13-19](https://github.com/eea/plone-backend/releases/tag/6.0.13-19)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.2 ~ 1.3
##### eeacms/plone-backend:[6.0.13-18](https://github.com/eea/plone-backend/releases/tag/6.0.13-18)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.1 ~ 1.2
##### eeacms/plone-backend:[6.0.13-17](https://github.com/eea/plone-backend/releases/tag/6.0.13-17)
###### Dependency updates

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 1.2.1.dev3 ~ 1.4.0

###### New packages

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.1

###### Internal

- feat: added pas.plugins.eea - refs #281898 - [Alexandru Ghica - [`25b08d2`](https://github.com/eea/plone-backend/commit/25b08d232d01243e1b8f20eb46e3dd427083cb8d)]

