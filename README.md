# JointPal

A HackCamp 2023 prototype for browsing stretches by body area. Pick a joint on the body map to see illustrated instructions and animated examples.

## Run locally

Install Node.js and npm, then run the following commands.

```sh
git clone https://github.com/2bato/hackcamp.git
cd hackcamp
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000) and select an elbow to see the flexor and wrist extensor stretches. The body map and stretch pages work without an account or API access.

## Prototype limits

The sign-up and login buttons are placeholders. Skip the symptom form when trying the demo. It sends text to an external service and should never receive personal health information.

## Code

- [Body map](src/bodymap.js) links each joint to a stretch page.
- [Router](src/index.js) maps URLs to React components.
- [Stretch pages](src/stretches/) contain the instructions and animations.
