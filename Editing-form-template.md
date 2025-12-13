[Editing form template](https://github.com/teamformpress/docs.formpress/wiki/editing-form-template/)
------------------------------------------------------------------------

You can edit the form template of a contact form in the [**Form** tab panel](https://github.com/teamformpress/docs.formpress/wiki/admin-screen/). HTML and Formpress’s [form-tags](https://github.com/teamformpress/docs.formpress/wiki/tag-syntax/) can be used in a form template.

A form-tag works as a placeholder for an HTML form control (e.g. a text input field) or a set of form controls (e.g. a group of checkboxes). Form-tags are replaced with HTML when rendering the form.

A form-tag must follow specific [syntax rules](https://github.com/teamformpress/docs.formpress/wiki/tag-syntax/). Otherwise, the form-tag won’t work correctly. Still, it is not necessary to remember the syntax because you can use the tag-generator tools to generate correct form-tags.


<img width="1443" height="905" alt="editing-form-templates" src="https://github.com/user-attachments/assets/8faf570e-78b9-4ea3-b52c-63d8b7a5cb37" />


Screenshot of the Form tab panel

Note that changes in a form template are not automatically reflected in the mail settings of the contact form. Therefore, if you have added a form-tag to a form template, you will need to manually [add a corresponding mail-tag](https://github.com/teamformpress/docs.formpress/wiki/tag-syntax/) in mail settings which are in the [**Mail** tab panel](https://github.com/teamformpress/docs.formpress/wiki/setting-up-mail/).