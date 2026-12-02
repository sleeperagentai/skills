# architecture-diagram

Draws a dark-themed architecture diagram as one self-contained HTML file with inline SVG, colour-coded by component type (frontend, backend, database, cloud, security, message bus). Reach for it when you want a system, cloud or network topology picture you can open in a browser and export to PNG or PDF.

## Example prompts

- "Draw an architecture diagram of our checkout system: a Next.js storefront behind CloudFront, an API gateway, order and payment services that talk over Kafka, plus Postgres and Redis, all in AWS eu-west-1."
- "Make a network topology diagram of our Kubernetes cluster: ingress controller, three namespaces, the service mesh and the security groups around the database subnet."
- "Read `docker-compose.yml` and turn it into an architecture diagram, saved as `docs/architecture.html`."

## Example output

![Dark architecture diagram of a checkout system: shoppers, CloudFront, a Next.js storefront, an API gateway, order and payment services joined by a Kafka topic, PostgreSQL and Redis, inside an AWS eu-west-1 region boundary, with three summary cards below](readme-media/checkout-architecture.png)

Output of the first prompt above, captured from a real run of the skill.

The result is a single `.html` file built from the skill's template. It has a header, the SVG diagram with a legend, three summary cards, and a small export menu in the top right corner (copy as image, PNG, PDF).
