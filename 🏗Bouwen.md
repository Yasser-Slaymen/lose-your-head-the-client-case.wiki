Na de ontwerpfase,b en ik verdergegaan naar de bouwfase. Tijdens dit project ben ik bezig geweest met Sveltekit en Prismic.

## Sveltekit
"SvelteKit is a framework for building web applications of all sizes, with a beautiful development experience and flexible filesystem-based routing."
## Prismic
Ik heb het Headless CMS Prismic.io gebruikt. Hierbij worden de tabellen met behulp van Prismic gefetched. daarna de data renderen in mijn project.
## Code 
Hieronder zie je een voorbeeld van wat code die ik heb geschreven voor dit project.

 * ` 
import { error } from '@sveltejs/kit'
import createClient from '$lib/utils/prismicio.js'

export async function load({ fetch, request }) {
  const client = createClient({ fetch, request })
  const documents = await client.getAllByType('the_cliente_case')

    if (documents) {
        return { 
          documents
        }
    } error(404, 'Not found')
}
`

