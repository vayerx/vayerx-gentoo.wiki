## Localization (Russification)
``/etc/make.conf``

    USE="unicode"
    LINGUAS="en ru"

***
``/etc/conf.d/consolefont``

    consolefont="cyr-sun16"
    consoletranslation="cp1251_to_uni"

***
``/etc/conf.d/keymaps``

    keymap="-u ru"
    windowkeys="YES"
    extended_keymaps=""
    dumpkeys_charset="koi8-r"
    fix_euro="NO"

***
``/etc/env.d/02locale``

    LC_CTYPE="ru_RU.utf8"
    LC_COLLATE="ru_RU.utf8"

