Mynote: [Hide Google reCAPTCHA V3 Badge Without Breaking The Rules](https://terryl.in/en/hide-recaptcha-v3-badge/)

According to Google [reCAPTCHA's FAQ](https://developers.google.com/recaptcha/docs/faq "reCAPTCHA's FAQ") page, it says, we are allowed to hide the reCAPTHCA badge if we clarify the following text on the pages where we use reCAPTHCA.

## Branding

```html
This site is protected by reCAPTCHA and the Google
    <a href="https://policies.google.com/privacy">Privacy Policy</a> and
    <a href="https://policies.google.com/terms">Terms of Service</a> apply.
```

It is a very important thing we need to do to avoid breaking the rules.

## How?

The way to remove reCAPTCHA V3 Badge is very simple, just to the following code in any location of your web pages.

```
<style>
    .grecaptcha-badge {
        display: none !important;
    }
</style>
```

Or put the CSS code into your CSS file.

## Example

![Google reCAPTCHA V3 ](https://terryl.in/wp-content/uploads/2019/04/5cb435431c03d.png)

It turns out to look like the screenshot above.