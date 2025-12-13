<img width="992" height="813" alt="message-tab" src="https://github.com/user-attachments/assets/9d357145-549d-4936-b942-978e4b74bdd4" />


You can edit messages used in various situations in the [**Messages** tab panel](https://github.com/teamformpress/docs.formpress/wiki/admin-screen/). Some messages are notifications to the submitter of the status of the contact form, such as:

*   _Thank you for your message. It has been sent._
*   _One or more fields have an error. Please check and try again._

Other messages are notifications that there is a validation error in the input field:

*   _This field is required._
*   _This telephone number is invalid._

[HTML tags or entities cannot be used in a message](https://github.com/teamformpress/docs.formpress/wiki/html-is-not-allowed-in-messages/), so use plain text only. You’ll see a [warning](https://github.com/teamformpress/docs.formpress/wiki/configuration-errors/html-in-message/) when you insert HTML into a message.

On the other hand, you can use Contact Form 7’s [mail-tags](https://github.com/teamformpress/docs.formpress/wiki/tag-syntax/) in a message. This may be useful when you want to embed a user input into a message, like the following example:

*   _Thanks \[your-name\], your message has been sent!_

This `[your-name]` is a mail-tag that will be replaced with an actual user input through the your-name field.

#### See also

*   **[Form in your language](https://github.com/teamformpress/docs.formpress/wiki/form-in-your-language/)** explains how you can get the messages localized.