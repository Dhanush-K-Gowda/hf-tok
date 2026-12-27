# HF-TOK

Discover Hugging Face AI models in a TikTok-style vertical infinite-scroll feed.

**Live demo:** [hf-tok.vercel.app](https://hf-tok.vercel.app)

## Features

- Fetches live model metadata directly from the Hugging Face Hub API (`https://huggingface.co/api/models`).
- Infinite scrolling powered by `IntersectionObserver` (loads 10 models per batch as you reach the end of the feed).
- Animated card transitions with Framer Motion.
- Shows each model's ID, pipeline tag, description, likes, downloads, author, and a direct link to its Hugging Face model card.

## Tech stack

- Next.js 15 & React 19
- TypeScript
- Tailwind CSS
- Framer Motion
- Lucide React

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## License

[MIT](LICENSE)
