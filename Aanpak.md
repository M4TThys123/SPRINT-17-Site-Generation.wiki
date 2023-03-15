Ik heb al mijn documentatie in Issues verwerkt met descriptive commit messages;.

## To-Do:
- [x] jouw code een statische website ‌build;
- [x] jouw code automatisch opnieuw gebuild wordt en gepubliceerd wordt naar de live site bij een push naar GitHub of na een update van de content(continuous deployment);
- [x] de statische website online te bekijken is;
- [x] documenteer het verschil in respons tijd en het het verschil in kilobytes.

Om je pagina te laden zonder `Server-Side Rendering`, moet je de build van te voren renderen. Hiervoor ga ik een  `SvelteKit` adapter gebruiken. 

## Install dependency 
```bash
npm i -D @sveltejs/adapter-static@next
```

Kreeg deze error, daarom heb ik de install geforced
![Schermafbeelding 2023-01-26 om 13 38 28](https://user-images.githubusercontent.com/70703948/214837494-e05b28e0-5ea1-426d-b1c0-f05c7594e5a1.png)

```bash
npm i -D @sveltejs/adapter-static@next --force
```

[M4TThys123](https://github.com/M4TThys123) added a commit that referenced this issue [on Jan 26](https://github.com/M4TThys123/SPRINT-17-Site-Generation/issues/1#ref-commit-5e94c63)
@M4TThys123
[⬆️](https://github.com/M4TThys123/SPRINT-17-Site-Generation/commit/5e94c63170e4bca9d4fd3cc398082917e0ef8e40) [Install dependency](https://github.com/M4TThys123/SPRINT-17-Site-Generation/commit/5e94c63170e4bca9d4fd3cc398082917e0ef8e40) [@sveltejs/adapter-static@next](https://github.com/M4TThys123/SPRINT-17-Site-Generation/commit/5e94c63170e4bca9d4fd3cc398082917e0ef8e40) https://github.com/M4TThys123/SPRINT-17-Site-Generation/issues/1