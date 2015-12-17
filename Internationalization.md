# Internationalization (i18n)

While IkaLog is Japanese-based software as of today, hasegaw (and probably other IkaLog developers) are flexible to support other language versions of Splatoon - if developers are interested in expanding language support. In fact, more than 50% of Splatoon sales are non-Japanese version. I'd happy to expand this software to more people, according to Nintendo IR, so I18N support defintely expands IkaLog opportunity. 

Contact: @hasegaw at Twitter.


## What we need

- Engineering resource (Python program development, and mask data manipulation)
- Screenshots and very HQ videos (>6Kbps x264 recommended), to manipulate masks and test.

## Tasks

- Rename Japanese-dedicated mask data to ja_* (or dig ja/ sub directory?)
- Move onto gettext (or better) I18N framework.
- How we should switch multiple languages?
- Update ikalog/constats.py to add key-text translation for specific language
- Some recognition algorithms need to be altered to specific version, or disabled. E.g. SplatFesta title recognition.
- Translate comments in IkaLog source, and documentation into English

## Notes

- Documentation, Wiki postings, For pull requests,  and commit logs, either English or Japanese are accepted. I'm very flexible for any inklings.