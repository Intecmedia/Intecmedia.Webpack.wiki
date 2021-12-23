## Desktop first 
* верстка начинается с десктоп разрешение (см. пример ниже)
* постепенно адаптируется от большего разрешения к меньшему
* самый популярны способ и легкий

```scss
.example {
    padding: $padding-lg;

    @include media-breakpoint-down(md) {
       padding: $padding-md;
    }

    @include media-breakpoint-down(xs) {
       padding: $padding-xs;
    }
}
```

## Modile first 
* верстка начинается с телефонного разрешение (см. пример ниже)
* постепенно адаптируется от меньшего разрешения к большему
* предпочтительны способ но сложный
* потенциально более производительный код для целевого телефона -- т.к. меньше каскада

```scss
.example {
    padding: $padding-xs;

    @include media-breakpoint-up(md) {
       padding: $padding-md;
    }

    @include media-breakpoint-up(lg) {
       padding: $padding-lg;
    }
}
```
