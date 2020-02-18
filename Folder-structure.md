Folder structure is created and inspired by [React Folder Structure Suggestion](https://reactjs.org/docs/faq-structure.html)


Ideally based on feature/routes. And grouping further nested and gradually to better understanding and tracking. (developer friendly)

```
.
├── Dockerfile
├── LICENSE
├── README.md
├── docker-compose.yml
├── package.json
├── public
│   ├── favicon.ico
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
├── src
│   ├── __MOCKS__                [mock heaven]
│   │   └── mock_data.js
│   ├── api                      [Api related config]
│   │   ├── client.ts
│   │   ├── dataProvider.ts
│   │   ├── generatedTypes       [Generated types from backend Graphql by Apollo Codegen]
│   ├── assets
│   │   └── styles               [usually base css (normalize css, configurations, only generic/reusable)]
│   ├── common                   [Things can be reused frequently inside the app]
│   │   ├── materialUI           [MaterialUI config (theme, variables..)]
│   │   └── translation          [translation jsons, translation config]
│   ├── domain                   [domain specific, not usually reused]
│   │   ├── application          [application (header, navbar, footer)]
│   │   ├── authentication       [authentication views, configurations]
│   │   ├── dashboard            [main dashboard]
│   │   └── venues               [venues]
│   ├── index.tsx
│   ├── react-app-env.d.ts
│   ├── routes.tsx
│   ├── serviceWorker.ts
│   ├── setupTests.ts
│   └── types.d.ts
├── tsconfig.json
└── yarn.lock
```