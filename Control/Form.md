# Form
A `Form` is a VBox object that, using a structure model (`@Form` & [@FormField](https://github.com/HugoQuinn2/fxpopup/wiki/FormField)) and a validation model (`implements FxPopupForm<T>`), automatically generates a form.

> If an exception is thrown in the validation model, the message will be displayed in `.form-error`

## XML Strcuture

```xml
Form (.form)
├── HBox (.form-header)  
│   ├── Label (.form-title)
│   ├── Region
│   └── Button (.form-close-button)
├── VBox (.form-body)
│   ├── VBox (.form-fields-container)
│   ├── Label (.form-error)
│   └── Button (.form-send-button)
├── HBox (.form-footer) 
```

## Contructos

### `Form(Object referenceObject)`

- Params:
    - `referenceObject`: The model structure

Create a form with a reference model, this most contain `@Form`

## Exceptions

|Type| Condition | Message |
|--|--|--|
| `NullPointerException` | The structure model does not have the `@Form` annotation | `Object <%s> required annotation @Form` |
|`NullPointerException`| The structure model does not refer to the verification model |`Object <%s> required param validator.`|
|`NullPointerException`| The structure model does not have the name parameter |`Object <%s> required param name.`|
|`IllegalArgumentException`| An `@FormField` does not match the field type with the variable type |`Invalid field type for @%s. Required String, managed: <%s>`|
|`IllegalArgumentException`| An `@FormField` does not match the field type with the variable type |`Invalid field type for @%s. Required Integer, Double or Long, managed: <%s>`|
|`IllegalArgumentException`| An `@FormField` does not match the field type with the variable type |`Invalid field type for @%s. Required Boolean, managed: <%s>`|
|`IllegalArgumentException`| An `@FormField` does not match the field type with the variable type |`Invalid field type for @%s. Required String or Long, managed: <%s>`|

## Example usage

### Quick start
To create an automatic form, we need the structure template and the verification template. In this, we will create a user registration form.

> To discover all the field types you can create and the verifications you can add, go to [@FormField](https://github.com/HugoQuinn2/fxpopup/wiki/FormField)..

#### Structure model

```java
@Form(name = "User Registration", validator = UserRegistrationFormValidation.class)  
public class UserRegistrationForm {  
  @FormField(label = "Full name", placeholder = "Write your full name...", required = true)  
  private String fullName;  
  @FormField(label = "User name", placeholder = "Write your user name...", required = true)  
  private String userName;  
  @FormField(label = "Email", placeholder = "Write your email...", required = true, type = FieldType.EMAIL)  
  private String email;  
  @FormField(label = "Password", required = true, type = FieldType.PASSWORD)  
  private String password;  
  @FormField(label = "Password verification", required = true, type = FieldType.PASSWORD, context = "The password must contain numbers and capital letters")  
  private String passwordValidation;  
} 
```

#### Verification model

```java
public class UserRegistrationFormValidation implements FxPopupForm<UserRegistrationForm> {  
  @Override  
  public boolean validate(UserRegistrationForm userRegistrationForm) throws Exception {
	  if(!userRegistrationForm.getPassword().equals(userRegistrationForm.getPasswordValidation()))  
		  throw new IllegalArgumentException("The 'Password' and 'Password verification' most be equal");  
  
      if (!Pattern.matches(userRegistrationForm.getPassword(), "^(?=.*[A-Z])(?=.*\\d).+$"))  
		  throw new IllegalArgumentException("The password must contain numbers and capital letters");  
  
        return true;  
  }  
  
  @Override  
  public void isValidForm(UserRegistrationForm userRegistrationForm) throws Exception {  
	  saveUser(userRegistrationForm);  
  }  
}
```
#### Implementation
```java
Form userRegistration = new Form(new UserRegistrationForm());
```

<p align="center">  
  <img src="https://github.com/user-attachments/assets/ff2b4623-4be5-43fe-a5e7-f4574e5cf48c">  
</p>  