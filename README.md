# paranoia-site

What serves [paranoia.ottoapp.dev](https://paranoia.ottoapp.dev/), and where the app's installer is: the newest one is always [Paranoia-Setup.exe](https://github.com/JuicyPasta/paranoia-site/releases/latest/download/Paranoia-Setup.exe).

There is no site in here. The pages come from `paranoia/` in [juicypasta.github.io](https://github.com/JuicyPasta/juicypasta.github.io), and `mirror.py` copies them to the root of paranoia.ottoapp.dev every hour, or when asked:

```sh
gh workflow run mirror.yml -R JuicyPasta/paranoia-site
```

A page can only use files of its own folder. If one points at anything else, the mirror stops and publishes nothing until it's fixed.

```sh
python mirror.py ../juicypasta.github.io out    # the site, as it would be published
python -m pytest -q test_mirror.py
```

The releases are the app itself. `latest.yml` and its signature are how installed copies find an update; they check the signature and the file's hash before they run anything. The app's code isn't public.
