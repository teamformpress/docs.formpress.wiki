You can edit email templates very flexibly. Not only the message body, but you can also edit message header fields as well. You can even use HTML in a message if needed.

You can edit the email template in the [**Mail** tab panel](https://contactform7.com/admin-screen/).

<img width="986" height="817" alt="mail-tab" src="https://github.com/user-attachments/assets/07b1a051-df63-4305-8700-ae685133e0eb" />

Mail tab panel

#### To field[#To field](#to-field)

Set the recipient email address here. You can use [mail-tags](https://contactform7.com/tag-syntax/#mail_tag) in this field.

Specify values in the valid mailbox syntax, or [you’ll get a configuration error](https://contactform7.com/configuration-errors/invalid-mailbox-syntax/).

#### From field[#From field](#from-field)

Set the sender email address here. You can use [mail-tags](https://contactform7.com/tag-syntax/#mail_tag) in this field.

This field value should be an email address that belongs to the same domain as the web site. Otherwise [you’ll get a configuration error](https://contactform7.com/configuration-errors/email-not-in-site-domain/).

#### Subject field[#Subject field](#subject-field)

Set the subject of the message here. You can use [mail-tags](https://contactform7.com/tag-syntax/#mail_tag) in this field.

#### Additional headers[#Additional headers](#additional-headers)

You can insert additional message header fields here, [such as Cc and Bcc](https://github.com/teamformpress/docs.formpress/wiki/adding-cc-bcc-and-other-mail-headers/). There should be one field per line. You can embed [mail-tags](https://github.com/teamformpress/docs.formpress/wiki/tag-syntax/#mail_tag) anywhere in these fields.

#### Message body[#Message body](#message-body)

This is the message body; you can embed [mail-tags](https://github.com/teamformpress/docs.formpress/wiki/tag-syntax/#mail_tag) anywhere in this field.

If you select the **Exclude lines with blank mail-tags from output** checkbox, lines including mail-tags that have empty values will be excluded from the message body of the actual email output.

By default, plain text is used for the message body. To [use HTML](http://en.wikipedia.org/wiki/E-mail_header#Plain_text_and_HTML), select the **Use HTML content type** checkbox.

#### File attachments[#File attachments](#file-attachments)

If you attach [uploaded files](https://github.com/teamformpress/docs.formpress/wiki/file-uploading-and-attachment/) to this email, put [mail-tags](https://github.com/teamformpress/docs.formpress/wiki/tag-syntax/#mail_tag) for the uploaded files into the **File attachments** field. You can also attach files from the server ([local file attachment](https://github.com/teamformpress/docs.formpress/wiki/file-uploading-and-attachment/#local-file-attachment)).

#### Mail (2)[#Mail (2)](#mail-2)

**Mail (2)** is an additional mail template. It is often used as an autoresponder, but you can use it for any purpose. **Mail (2)** is sent only when the primary **Mail** has been sent successfully.

#### See also

*   [Best practice to set up mail](https://github.com/teamformpress/docs.formpress/wiki/best-practice-to-set-up-mail/)
*   [Special mail-tags](https://github.com/teamformpress/docs.formpress/wiki/special-mail-tags/)