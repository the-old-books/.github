# The Old Books

Reading editions of books that have outlived the worlds that made them. Each book begins with its text. A beautiful edition should still be worth reading if nobody ever writes a note in the margin.

| Collection | Standalone editions |
| --- | --- |
| [Babylon](https://github.com/the-old-books/babylon) | [Gilgamesh](https://github.com/the-old-books/gilgamesh) |
| [China](https://github.com/the-old-books/china) | [Dream of the Red Chamber](https://github.com/the-old-books/dream) |
| [England](https://github.com/the-old-books/england) | |
| [Greece](https://github.com/the-old-books/greece) | |
| [India](https://github.com/the-old-books/india) | |
| [Rome](https://github.com/the-old-books/rome) | |

## How we make an edition

1. Start in the collection. Give a book its own repository when it needs a separate edition or editorial workflow.
2. Follow the source's divisions. Keep conventional book, chapter, line, and verse numbers. In a work of prose, use stable editorial passage IDs and say how they were assigned in the repository.
3. Preserve the complete source-language text and pair translations at the smallest boundary that both sources support. Leave a gap visible when an edition lacks a translation. Keep enough source information in the repository to verify every pairing.
4. Set each unit as its own reading block with a place for commentary. Build the book with its title, the navigation it needs, and the text. Keep source credits, licenses, and build notes beside the source files.
5. Track the inputs needed to rebuild the edition. Keep proofs, logs, font caches, and oversized originals out of Git when a smaller reading asset serves the book.

## The editable page

Keep chapter files in reading order, as in We The Nameless. Each verse block
has a source-language argument, a translation argument, and a commentary
argument. A source citation belongs with the block, so adding a note never
changes what passage the reader is looking at.

```tex
% Source reference: 1.1
\Verse
{
    \hP{<source-language text>}
}
{
    \eP{<translation>}
}
{
    % Commentary goes here.
}
```

Put historic display lettering in the typesetting layer. Keep the reading
text, editorial accents, and reference keys available for collation.

The Old Books is the reading series and Logos Demos is its publishing imprint. Logos Demos is also where we write and comment line by line. Shower Shoes 少兒書 is our shelf of books for beginners.

# Repositories

- [.github](https://github.com/the-old-books/.github) — Organization profile and public repository catalog.
- [babylon](https://github.com/the-old-books/babylon) — Mesopotamian reading editions of Gilgamesh and Enuma Elish.
- [china](https://github.com/the-old-books/china) — Eleven reading editions of Chinese classics with original texts, English translations, and passage references.
- [dream](https://github.com/the-old-books/dream) — An illustrated edition of Dream of the Red Chamber with Chinese text and Joly’s English translation of chapters 1–56.
- [england](https://github.com/the-old-books/england) — An edition of Beowulf with Old English and English translation.
- [gilgamesh](https://github.com/the-old-books/gilgamesh) — A standalone edition of the Epic of Gilgamesh with cuneiform sources and translations.
- [greece](https://github.com/the-old-books/greece) — Reading editions of the Iliad and Odyssey with polytonic Greek and English.
- [india](https://github.com/the-old-books/india) — Reading editions of the Bhagavad Gita, Mahabharata, and Ramayana.
- [rome](https://github.com/the-old-books/rome) — A reading edition of the Aeneid with Latin and English.
- [seneh-nahas-hasen](https://github.com/the-old-books/seneh-nahas-hasen) — A reading edition about biblical Hebrew words for the burning bush, serpent, and ivory.
- [the-old-books.github.io](https://github.com/the-old-books/the-old-books.github.io) — Source for the [organization’s GitHub Pages site](https://the-old-books.github.io/).
