# Localization (l10n)

While IkaLog is Japanese-based software as of today, hasegaw (and probably other IkaLog developers) are flexible to support other language versions of Splatoon - if developers are interested in expanding language support. In fact, more than 50% of Splatoon sales are non-Japanese version, according to Nintendo IR. I'd happy to expand this software to more people,and I18N support defintely expands IkaLog community. 

Contact: @hasegaw at Twitter.


## What we need

- Engineering resource (Python program development, and mask data manipulation)
- Screenshots and very HQ videos (>6Mbps x264 recommended), to manipulate masks and test.

## Current Implementation

- Users should define environment variable IKALOG_LANG=en (or "ja" by default)
- IkaUtils.get_lang() returns locale code ('ja', 'en', ...)
- IkaMatcher (Graphics matching class) will load masks from masks/(lang)/ as possible
- If IkaLog code needs to change behaviors, refer IkaUtils.get_lang() to know the locale.

## Tasks to add specific language version support

- Update ikalog/constants.py to support local language
- Dig masks/(lang)/ and add corresponding mask data into the directory
- Some recognition algorithms need to be altered to specific version, or disabled. E.g. SplatFest title recognition.
- Some recognition ML models need to be trained for specific version, or disabled. E.g. SplatFest title recognition, deadly_weapons (cause of death).

## L10N support - Core Tasks

- Move Japanese mask data to masks/ja/
- Move onto gettext (or better) I18N framework.
- Translate comments in IkaLog source, and documentation into English

## Notes

- Documentation, Wiki postings, For pull requests,  and commit logs, either English or Japanese are accepted. I'm very flexible for any inklings.