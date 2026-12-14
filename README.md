# To Comment or Not To Comment

[![Build and Deploy Presentation](https://github.com/IndrajeetPatil/to-comment-or-not/actions/workflows/build-presentation-python.yaml/badge.svg)](https://github.com/IndrajeetPatil/to-comment-or-not/actions/workflows/build-presentation-python.yaml)

This presentation summarises my understanding of best practices for code comments in software development.

The slides can be seen at:
<https://www.indrapatil.com/to-comment-or-not/>

[![introductory slide](media/pipe.webp)](https://www.indrapatil.com/to-comment-or-not/)

## Running locally

Install [uv](https://docs.astral.sh/uv/), [Quarto](https://quarto.org/), and [just](https://github.com/casey/just) (`brew install just` on macOS), then install the dependencies and preview the slides locally:

```bash
just install
just preview
```

## Acknowledgements

The visual design uses a colourblind-friendly palette with ColorBrewer purple and gold callouts (see [DESIGN.md](DESIGN.md)).

Third-party artwork and comics remain under their original terms and are included for illustration and commentary:

- Title slide artwork (`media/pipe.webp`): René Magritte's *The Treachery of Images* (*Ceci n'est pas une pipe*)
- Code commenting comic (`media/more-comments.webp`): Geek & Poke

## Licence

Repository-authored material is released under the [CC0 1.0 Universal](LICENSE) licence. Third-party images keep their own licences and terms.

## Feedback

Feedback and suggestions are welcome in [the issue tracker](https://github.com/IndrajeetPatil/to-comment-or-not/issues).
