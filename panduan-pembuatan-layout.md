setiap layput terbagi menjadi dua bagian yaitu
1. bagian view
> adalah satu folder layout yang akan diletakan di folder aplications/view/layout
2. bagian asset
> adalah satu folder yang akan diletakan di folder asset

Aturan pembuatan layout

> nama folder view dan asset harus sama,

> khusus untuk folder view harus memiliki satu file header.php dan satu file footer.php

> tambahkan sriptini di bagian header 

```
<!--load additional CSS? load here -->
<?php if (isset($css)) { foreach($css as $cx) { ?>
<link rel="stylesheet" href="<?php echo resource_url($cx);?>">
<?php } }?>
```

> tambahkan script ini di ujung file footer.php

```
<?php
/**
 * Javascript library  embedding
 */
if (isset($js_lib)) {
    foreach ($js_lib as $jb) {
        echo '<script type="text/javascript" src="' . resource_url($jb) . '"></script>';
    }
}

/**
 * non library Javascript  embedding
 */


if (isset($js)) {
    foreach ($js as $j) {
        $this->view($j);
    }
}
?>
```
