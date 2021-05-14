# Hyvä compatibility

`app/design/frontend/Your/HyvaTheme/Magento_Theme/templates/elements/kiyoh.phtml`

```php
<?php

declare(strict_types=1);

use Magento\Framework\View\Element\Template;

/** @var Template $block */

?>
<div class="container mx-auto relative">
    <div
        class="w-11/12 lg:w-auto mx-auto border border-limburgia-gold border-2 rounded-md z-10 center-absolute h-24 -mt-12 bg-white flex items-center px-6 text-xl space-x-4">

        <?= $block->getChildHtml() ?>
    </div>
</div>

```