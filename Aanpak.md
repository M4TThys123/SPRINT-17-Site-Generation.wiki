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
<img width="842" alt="Screenshot 2023-03-15 at 13 43 29" src="https://user-images.githubusercontent.com/70703948/225312269-c102788c-c796-49c8-8e13-b8400272a112.png">
![Link](https://github.com/M4TThys123/SPRINT-17-Site-Generation/commit/5e94c63170e4bca9d4fd3cc398082917e0ef8e40)

## Set up `svelte.config.js` 
Na het installeren moet je nog `svelte.config.js` aanpassen
- [x] Vervang `sveltejs/adapter-auto` met `sveltejs/adapter-static`
- [x] Configureer de adapter met `pages`, `assets`, `fallback`.
- [ ] Voeg de `prerender` section toe.

`svelte.config.js`
```js
import adapter from '@sveltejs/adapter-static';

/** @type {import('@sveltejs/kit').Config} */
const config = {
	kit: {
		adapter: adapter({
			pages: 'build',
			assets: 'build',
			fallback: null
		})
	}
};

export default config;

```
<img width="847" alt="Screenshot 2023-03-15 at 13 45 19" src="https://user-images.githubusercontent.com/70703948/225312734-75feb66d-b2ac-479b-a229-94f5213ae0e3.png">

## Set up `+layout.js`
- [x] Maak een `+layout.js` ->`src/routes/+layout.js`
- [x] Defineer wat parameters in `+layout.js`


`+layout.js`

```js
export const prerender = true;
export const ssr = true;
export const trailingSlash = 'ignore';
```
<img width="847" alt="Screenshot 2023-03-15 at 13 46 21" src="https://user-images.githubusercontent.com/70703948/225313028-78948d6a-e2b9-4af5-a70e-f0765fec6250.png">

