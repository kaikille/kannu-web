# Kannu in a browser

What [https://kannu.taitoakaikille.fi](https://kannu.taitoakaikille.fi) serves: the web version of
Kannu for a group's members, with chat and the voice room.

The page is not edited here. `src/web/publish.mjs` in
[https://github.com/kaikille/kannu](https://github.com/kaikille/kannu) writes it, and each publish
names the commit there that holds its source, that of `build/marmot.js` included. The design and the
issues are there too.

Only the web version is ever published here. A browser keeps what a page saves for each address
apart, so nothing else may stand at the address that keeps a member's key.

The code is AGPL-3.0-or-later, see [LICENSE](LICENSE), and the rest CC BY-SA 4.0, see
[LICENSE-PROSE](LICENSE-PROSE). The programs of others in `build/marmot.js` are listed with their
licences in [build/marmot-licences.txt](build/marmot-licences.txt).
