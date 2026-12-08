# Bruno Backstage Plugin Demo Data

The catalog data behind the [Bruno Backstage plugin](https://github.com/usebruno/bruno-backstage-plugin) and [backstage.usebruno.com](https://backstage.usebruno.com). It references Spotify's public APIs and pairs them with the Bruno collections that call them, along with the services, systems and teams around them.

The catalog follows the same layout as Backstage's own examples in [`packages/catalog-model/examples`](https://github.com/backstage/backstage/tree/master/packages/catalog-model/examples).

## What's inside

```
.
├── all.yaml              registers everything below in one go
├── catalog/
│   ├── all-apis.yaml     one Location file per kind
│   ├── all-components.yaml
│   ├── all-domains.yaml
│   ├── all-resources.yaml
│   ├── all-systems.yaml
│   ├── org.yaml          the teams and their people
│   ├── apis/
│   ├── components/
│   ├── domains/
│   ├── org/
│   ├── resources/
│   └── systems/
└── collections/
    └── <collection>/
        ├── catalog-info.yaml   the Bruno entity for this collection
        ├── opencollection.yml
        ├── environments/
        └── <folders of requests>
```

### The APIs

| API | System | Owner |
| --- | --- | --- |
| Spotify Catalog API | artist-engagement-portal | Artists Team |
| Spotify Search & Browse API | artist-engagement-portal | Artists Team |
| Spotify Library & Users API | artist-engagement-portal | Artists Team |
| Spotify Player API | audio-playback | Playback Team |
| Spotify Playlists API | audio-playback | Playback Team |
| Spotify Podcasts & Audiobooks API | podcast | Podcast Team |
| Spotify Ads API | ads-platform | Ads Team |

The first six are slices of Spotify's official [Web API](https://developer.spotify.com/reference/web-api/open-api-schema.yaml) spec, split by topic. The Ads API uses Spotify's official [Ads API v3](https://developer.spotify.com/reference/ads-api/v3/api.yaml) spec. Each API is provided by a component, and most are also used by other components, so the relationships graph in Backstage has something to show.

### The collections

Each collection was generated from the specs above with the Bruno CLI and is saved in the OpenCollection YAML format. A collection can cover more than one API, and an API can have more than one collection, just like in a real team.

| Collection | Owner | APIs |
| --- | --- | --- |
| Spotify Web API | Engineering | Spotify Catalog API, Spotify Search & Browse API, Spotify Player API, Spotify Playlists API, Spotify Library & Users API, Spotify Podcasts & Audiobooks API |
| Spotify Music Discovery | Artists Team | Spotify Catalog API, Spotify Search & Browse API |
| Spotify Playback | Playback Team | Spotify Player API |
| Spotify Playlists & Library | Playback Team | Spotify Playlists API, Spotify Library & Users API |
| Spotify Podcasts | Podcast Team | Spotify Podcasts & Audiobooks API, Spotify Library & Users API |
| Spotify Ads Campaigns | Ads Team | Spotify Ads API |

The link between a collection and its APIs lives in the collection's `catalog-info.yaml`, under `spec.partOf`. Open any API in Backstage and its collections appear on the Collection tab.

## Using it in your Backstage app

Make sure the GitHub integration is set up in your `app-config.yaml` (a token avoids GitHub's rate limits), and allow the kinds this repo uses:

```yaml
catalog:
  rules:
    - allow: [Component, System, API, Resource, Location, Domain, Group, User, Bruno]
```

Then register the whole repo with one location:

```yaml
catalog:
  locations:
    - type: url
      target: https://github.com/usebruno/bruno-backstage-plugin-demo-data/blob/main/all.yaml
```

If you'd rather pick and choose, point at the individual files instead, for example `catalog/all-apis.yaml`, `catalog/org.yaml` or a single collection's `catalog-info.yaml`.

You can also skip a collection's `catalog-info.yaml` and add it from your app config instead. Just don't register the same collection both ways, or you'll get a duplicate:

```yaml
bruno:
  collections:
    - type: url
      name: spotify-playback-collection
      title: Spotify Playback
      url: https://github.com/usebruno/bruno-backstage-plugin-demo-data/tree/main/collections/spotify-playback
      owner: playback-team
      partOf: api:default/spotify-player
```

## Making changes

Everything here is plain YAML, so edit away. A few things to keep in mind:

- When you add a file under `catalog/`, add it to the matching `all-*.yaml` (or `org.yaml` for teams) so Backstage picks it up.
- When you add a collection, give it a `catalog-info.yaml` and add that file to the root `all.yaml`.
