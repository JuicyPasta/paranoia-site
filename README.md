# paranoia-site

Where Paranoia's installers are. The newest ones are always [Paranoia-Setup.exe](https://github.com/JuicyPasta/paranoia-site/releases/latest/download/Paranoia-Setup.exe) for Windows and [Paranoia.dmg](https://github.com/JuicyPasta/paranoia-site/releases/latest/download/Paranoia.dmg) for a Mac with Apple silicon. Paranoia's website is [paranoia.coach](https://paranoia.coach/). Since 2026-12-16 its old address, [paranoia.ottoapp.dev](https://paranoia.ottoapp.dev/), only sends people there, and this repository is what serves it.

There is no site in here. Its three pages, each a redirect with no canonical link (the mirror accepts only this host's own address in one), come from `paranoia/` in [juicypasta.github.io](https://github.com/JuicyPasta/juicypasta.github.io), and `mirror.py` copies them to the root of paranoia.ottoapp.dev every hour, or when asked:

```sh
gh workflow run mirror.yml -R JuicyPasta/paranoia-site
```

A page can only use files of its own folder. If one points at anything else, the mirror stops and publishes nothing until it's fixed.

```sh
python mirror.py ../juicypasta.github.io out    # the site, as it would be published
python -m pytest -q test_mirror.py
```

The releases are the app itself. `latest.yml` (Windows), `latest-mac.yml` (Mac) and their signatures are how installed copies find an update; they check the signature and the file's hash before they run anything. `downloads.yml` tries both installers on a clean Windows and a clean Mac every Monday. It also leaves the version before the newest alone on a clean Windows and a clean Mac, until that has put the newest in by itself. `woke.yml` (by hand) tells the newest one on a clean Windows that the computer slept and woke up, and counts how often it looks for an update. The app's code isn't public.
