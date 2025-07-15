# `config/config.php`
```php

/*
Эта кука ставится в методе, загружающем данные для шаблона:

setcookie( getenv('AUTH.COOKIES.FILEMANAGER_STORAGE_PATH'), $map_alias, 0, '/');
setcookie( getenv('AUTH.COOKIES.FILEMANAGER_CURRENT_MAP'), $map_alias, 0, '/');
*/
$lme_map = $_COOKIE['kw_livemap_filemanager_storagepath'] ?? '';

//**********************
//Path configuration
//**********************

// DON'T TOUCH (base url (only domain) of site (without final /)).
$base_url ="http://".$_SERVER['HTTP_HOST'];

// path from base_url to base of upload folder (with start and final /)
$upload_dir = "/storage/{$lme_map}/images/";

// relative path from filemanager folder to upload folder (with final /)
$current_path = "../../storage/{$lme_map}/images/";

//thumbs folder can't put inside upload folder
// relative path from filemanager folder to thumbs folder (with final /)
$thumbs_base_path = "../../storage/{$lme_map}/thumbs/";
```

# `dialog.php`

```php
    // вместо 
    if (!is_dir($thumbs_path . $subdir)) {
        create_folder(false, $thumbs_path . $subdir);
    }
    // пишем
    create_folder($current_path . $subdir, $thumbs_path . $subdir);
```
Да, это совершенный говнокод, но альтернативы у нас, а переписывать всё - невозможно.

```php
        <?php
        // ~173 строчка. Можно убрать вот это всё, заменить на спрайт EN и хрен с ними с языками. 
        $sprite_lang_file = 'img/spritemap_' . $lang . '.png';
        $sprite_lang_file2 = 'img/spritemap@2x_' . $lang . '.png';
```

```php
if ($aviary_active) {
```
Этот блок убираем, сервис умер давным давно.


--- 
Альтернатива: https://github.com/Studio-42/elFinder 