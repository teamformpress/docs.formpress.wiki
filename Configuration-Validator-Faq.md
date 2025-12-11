# FAQ about Configuration Validator

**Formpress** 1.0+ introduces the **Configuration Validator**.  
The following are answers to frequently asked questions about the validator.

---

## This validator thing seems annoying. Why was it introduced?

Mail service providers apply stricter rules every year to protect users from spam and spoofing.  
We have seen increasing reports of failed email delivery caused by misconfigured forms.  

The **Formpress Configuration Validator** helps users find misconfigurations and maximize the success rate of email delivery.

---

## My forms have been working fine. Do I still need to validate them?

Even if your forms appear to work, you might be missing messages due to hidden misconfigurations.  
It’s strongly recommended to run the validator to ensure all forms are properly configured.

---

## What happens after running a validation?

Nothing changes in form behavior.  
Only warning messages are displayed for incorrect fields on the form editor screen.  
Only logged-in users who can edit forms will see these warnings.

---

## Does the validator stop forms from working if it finds errors?

No. The validation process does **not affect form functionality**, even if it detects misconfigurations.

---

## My form works despite configuration errors. Is that a bug?

No. Form behavior depends on the environment — hosting, mail server, or mailer application.  
A form might work in one environment but fail in another.  
Errors indicate potential risks, even if submissions seem successful.

---

## How can I resolve configuration errors?

See [How to Resolve Configuration Errors](How-to-Resolve-Configuration-Errors) for step-by-step instructions.

---

## Why must the From email belong to my site’s domain?

Sending email from a different domain (e.g., `user@yahoo.com` from your server) can trigger spam or spoofing filters.  
Using an address in your site domain reduces this risk.

---

## I still need to reply to the submitter. How do I do that if From isn’t their email?

Set the **Reply-To** header in additional headers:  Reply-To:`[your-email]`

Where `your-email` is the field name where the submitter enters their email.  
This ensures replies go to the submitter.

---

## I believe my configuration is correct, but the validator shows errors. Can I ignore them?

Yes — if you understand the errors and the risks associated with ignoring them.  
Errors indicate potential issues but may not prevent your form from working.

---

## How does the validator work? What does it check?

The **Formpress validator** performs **syntactic checks only**.  
It does not send emails or interact with external services.  
Validation runs locally and completes instantly.

---

## When does validation run?

Validation runs **every time you save a form**.

---

## Can I disable the Configuration Validator?

Yes. Add one of the following:

**Option 1: wp-config.php**

```php
define( 'FORMPRESS_VALIDATE_CONFIGURATION', false );
```

Option 2: functions.php
```
add_filter( 'formpress_validate_configuration', '__return_false' );
```

This disables validation globally.