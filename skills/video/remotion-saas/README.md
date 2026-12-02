# remotion-saas

Advice for building an app around Remotion, from a form that triggers a render to a full video editor. It covers which starter template or framework to pick, embedding a live preview with `<Player>`, and choosing where renders run (Lambda, Vercel, a Node.js server, Cloudflare).

## Example prompts

- "I'm building a Next.js app where users type a name and get a personalised birthday video. Show a live preview on the page and tell me how to render the MP4."
- "We deploy on Vercel. What is the simplest way to render Remotion videos from our API routes?"
- "Walk me through setting up Remotion Lambda for our React Router app."

## Example output

```text
Start from the Next.js App Router template (Tailwind), which is already
wired for Lambda rendering:
https://github.com/remotion-dev/template-next-app-dir-tailwind

Preview: embed the composition with @remotion/player and pass the form
state as inputProps.
```

```tsx
import {Player} from '@remotion/player';
import {BirthdayVideo} from './remotion/BirthdayVideo';

export const Preview: React.FC<{name: string}> = ({name}) => {
  return (
    <Player
      component={BirthdayVideo}
      inputProps={{name}}
      durationInFrames={120}
      compositionWidth={1920}
      compositionHeight={1080}
      fps={30}
      controls
    />
  );
};
```

```text
Rendering: use Remotion Lambda. I can guide you through the setup:
1. npx remotion add @remotion/lambda
2. Create the role, IAM user and policies, keep the keys in .env
   (REMOTION_AWS_ACCESS_KEY_ID, REMOTION_AWS_SECRET_ACCESS_KEY)
3. Deploy the function and the site, then check `npx remotion lambda quotas`
Before production: add auth, rate limiting and cost controls.
```

*Illustrative sample, not a recorded run.*
