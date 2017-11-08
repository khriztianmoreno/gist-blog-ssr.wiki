# Build a Server Rendered Vue.js App with Nuxt and Vuex
Vue.js has a first-class ecosystem to help construct Vue.js apps. This includes Nuxt.js which enables server-rendered applications and a page-based approach.

This workshop will start with an empty app and walk through how to use Vue.js for building the app, Nuxt.js for organizing the app, and Vuex for managing state.

![Nuxt Gists](https://raw.githubusercontent.com/khriztianmoreno/gist-blog-ssr/master/VueNuxtGists.png "Nuxt Gists")

## Prerequisities

To start this workshop you must have previously installed on your computer [nodejs](https://www.nodejs.org/)

*Rate Limiting*

*For requests using Basic Authentication or OAuth, you can make up to 5000 requests per hour. Authenticated requests are associated with the authenticated user, regardless of whether Basic Authentication or an OAuth token was used. This means that all OAuth applications authorized by a user share the same quota of 5000 requests per hour when they authenticate with different tokens owned by the same user.*

*For unauthenticated requests, the rate limit allows for up to 60 requests per hour. Unauthenticated requests are associated with the originating IP address, and not the user making requests.*

```sh
curl -H "Authorization: token OAUTH-TOKEN" https://api.github.com
```

## Translate
You can consult the guide in both Spanish and English.

- [Spanish](ES_README.md)
- [English](README.md)

## Workshop

This guide aims to be an aid to carry out the workshop autonomously.

1. [Setup Vue-CLI](#1-setup-vue-cli)
2. [Layout & Components](#2-layout--components)
3. [Pages & Routing](#3-pages--routing)
4. [Modules](#4-modules)
5. [Async Data](#5-async-data)
6. [Plugins](#6-plugins)
7. [Vuex Store](#7-vuex-store)
8. [ServerMiddleware vs Middleware](#8-servermiddleware-vs-middleware)
9. [Utils](#9-utils)
10. [Deployment](#10-deployment)
11. [Challenge](#11-mortar_board-challenge)
12. [Thanks](#12-thanks)
