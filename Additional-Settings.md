You can include additional settings to each Form by adding code snippets in the specific format into the **Additional Settings** tab panel in the [Form editor screen](https://github.com/teamformpress/docs.formpress/wiki/admin-screen/).

By default, Formpress supports the following types of settings.

#### Subscribers-only mode[#Subscribers-only mode](#subscribers-only-mode)

subscribers\_only: true

You may want to ensure that only logged-in users can submit your Form. In such cases, use the subscribers-only mode. In this mode, non-logged-in users can’t submit the Form and will see a message informing them that login is required, while logged-in users can use it as usual.

No anti-spam verification will be provided for Forms in the subscribers-only mode since only welcome people are supposed to be able to use them. If this assumption is not applicable to your site, subscribers-only mode probably isn’t a good option for you.

#### Demo mode[#Demo mode](#demo-mode)

demo\_mode: on

If you set `demo_mode: on` in the **Additional Settings** field, the Form will be in the _demo mode_. In this mode, the Form will skip the process of sending mail and just display “completed successfully” as a response message.

#### Skipping mail[#Skipping mail](#skipping-mail)

skip\_mail: on

The `skip_mail` setting works in the almost same manner as the `demo_mode`, but the `skip_mail` skips the mail sending only. Unlike `demo_mode`, `skip_mail` doesn’t affect other activities like storing messages with Flamingo.

#### Acceptance as validation

acceptance\_as\_validation: on

By default, an acceptance checkbox behaves differently from other types of fields; it does not display a validation error message even when the box is not checked. If you set `acceptance_as_validation: on` in the **Additional Settings** field, acceptance checkboxes in the Form behave in the same way as other form fields.

For details, see [Acceptance checkbox](https://github.com/teamformpress/docs.formpress/wiki/acceptance-checkbox/).

#### Flamingo settings

You can customize the **Subject** and **From** field values shown in the admin screen of [Flamingo](https://github.com/teamformpress/docs.formpress/wiki/save-submitted-messages-with-flamingo/). For more details, see [Save submitted messages with Flamingo](https://github.com/teamformpress/docs.formpress/wiki/save-submitted-messages-with-flamingo/).

#### Suppressing message storage[#Suppressing message storage](#suppressing-message-storage)

do\_not\_store: true

This setting tells message storage modules, such as Flamingo, not to store messages through this Form.