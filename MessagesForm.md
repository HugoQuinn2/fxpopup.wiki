# Messages forms
![alt text](img/Message_Form.png)

<p>FxPopup simplifies the process of creating forms automatically using <code>annotations</code> and <code>models</code>.</p>

<p>To generate automatic forms, <b>you need to define a form model and a validation class</b>. Additionally, if you want to display error messages on the form, throw an exception with the desired message. This message will automatically appear on the <code>Label (#messageError)</code> into parent form.</p>

## Form model.
<p>The model class to be used requires the <code>@MessageForm</code> annotation and the name and validator parameters. For each field, the <code>@MessageField</code> annotation must be added, for example:</p>

```java
@MessageForm(name = "Basic form.", validator = BasicformController.class)
public class Basicform {
    @MessageField()
    private String lastName;
    @MessageField()
    private String firstName;
}
```

### Message fields params.


<div style="overflow-x: auto;">
  
| Param | Type | Default | Use |
|:------|:-----|:--------|:----|
| label | <code>String</code> | <code>""</code> | Displays a label above the field
| placeholder | <code>String</code> | <code>""</code> | Place holder into field
| required | <code>boolean</code> | <code>false</code> | Field can´t be null or empty
| type | <code>FieldType</code> | <code>TEXT</code> | Field to show
| disabled | <code>boolean</code> | <code>false</code> | Disable field 
| icon | <code>FxPopIcon</code> | <code>NOTHING</code> | Displays a icon into field
| context | <code>String</code> | <code>""</code> | Displays a label below the field

### Example model form.
```java
@MessageForm(name = "User Log", validator = UserLogController.class)
public class UserLog {
    @MessageField(label = "User Name", placeholder = "Write user name...", required = true, icon = FxPopIcon.USER)
    private String userName;
    @MessageField(label = "Password", placeholder = "Write password...", type = FieldType.PASSWORD, required = true, icon = FxPopIcon.PADLOCK)
    private String password;
    @MessageField(placeholder = "Remember me", type = FieldType.CHECK)
    private boolean remember;
}
```

<p align="center"><img src="img/example_form.png" alt="Logo"></p>