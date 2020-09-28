The site was built using Vue.js and SCSS.

There are two components, and a main container.

## Containers

### Home.vue
This container loads the main data and create the header and main list.

## Components

### PlanetListItem.vue
This component render the "card" of every planet to be rendered in the main list. Here we can see the data to be sent to the detail view.

### PlanetDetail.vue
This component render the specific planet information, doing a fetch to the api.