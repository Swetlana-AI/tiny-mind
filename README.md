# Tiny Mind

Train a tiny language model on your own text. Watch next-token probabilities change, inspect 12 neurons and switch one off to test its influence. Runs locally.

[Open Tiny Mind](https://swetlana-ai.github.io/tiny-mind/) · [Explore the companion app](https://swetlana-ai.github.io/latent-universe/)

![Tiny Mind in the browser after 14 training passes](preview.png)

## First experiment

What happens to the next word if you silence a single neuron?

1. Train **Moonlight** with the opening `the moon`.
2. Select unit 12 and switch it off. Compare the probabilities for `dreams` and `sings`.
3. Restore the unit and rewind to an earlier pass. Does the same intervention still matter?

The inspector shows how each input and the bias contribute to a unit’s activation. Switching a unit off changes prediction and generation only. Training always uses all 12 units.

The separate **Post generator** builds a Markov chain directly from the editor, even before training. It accepts up to 100,000 tokens regardless of the neural capacity setting. A generated post can repeat source passages.

## Bring your own corpus

Paste text or import a UTF-8 `.txt` or `.md` file. Use **Train** or **+1 pass** to apply edits and start a fresh model. Both limits apply. The app rejects oversized input without truncation.

| Capacity | Total tokens | Distinct tokens |
| --- | ---: | ---: |
| Standard | 12,000 | 2,500 |
| Large | 50,000 | 5,000 |
| Experimental | 100,000 | 10,000 |

Text is limited to 1.2 million UTF-16 code units. The tokenizer lowercases text and separates punctuation. Every line starts a new sequence. Markdown syntax counts as text.

Try **+1 pass** to measure training time on your device. Each example scores the entire vocabulary, so doubling both text length and vocabulary roughly quadruples the scoring work. Pausing discards an unfinished pass. The history slider revisits completed passes. Reloading clears the session.

## Under the hood

A small feedforward neural language model learns from scratch with two input tokens, eight embedding dimensions per token, 12 tanh units and a softmax output. It trains by stochastic gradient descent for up to 60 passes with seed 72. Reported loss uses up to 512 examples from the training set. It measures fit to that text, not generalization.

## Run locally

Open `index.html` in a modern browser. All model code is inline JavaScript. No build step, API key or server is required. The app processes imported text locally. Keep private datasets out of the public repository.

Made by [Swetlana AI](https://swetlanaai.com/).
