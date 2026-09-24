# Who is your teen really talking to?

![stack](https://img.shields.io/badge/stack-Laravel%20package-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Teens get friend requests from people with attractive photos. Show them how to check where a photo comes from.

## Recipe: run it

- [ ] `composer require` this package (or add it as a path repository).
- [ ] Set `FACESEEK_REF` in `.env`.
- [ ] Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

## Recipe: set your referral code

The embed uses a `data-ref` attribute. The placeholder is `YOURCODE`:

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Recipe: what is going on under the hood

A service provider registers two Blade directives, `@faceSearchWidget` and `@aiDetectorWidget`. The referral code comes from config (`FACESEEK_REF`).

## Gotchas

- Auto-discovery reads `composer.json`; run `composer dump-autoload` after adding the package.
- Remember to cache config after changing `FACESEEK_REF` in production.

## More

API reference for the hosted FaceSeek search I mention in the docs: https://www.faceseek.online/resources#api

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).
