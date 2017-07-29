_**Name: Esha Mayuri**_

_**Class ID - 12**_

_**Umkc Id - em7gh@mail.umkc.edu**_

_**Deadline: 07/29/2017**_

**In class task:**

**Below is the program flow and individual classes and methods explanations for Baby Name Generator code:**

**Program flow:**

The inputs will be taken from the user for gender, minimum length of name, Maximum length of name, markov order and number of names required. 
They will be validated by transferring control to Input Validator class.
Once the inputs are as required the control will be transferred to Name Generator class where the corresponding boy or girl names file will be accessed and occurrences of each alphabet will be calculated. 
Then by randomly picking the characters we will be forming a name and validate it against the list of names from the file.
Then display it to the user.

**Individual classes and their functionalities are further explained.**

**Main.py:**

Importing a class Input validator so that calls can be made to this class.
Importing a class Name Generator so that calls can be made to this class.

Taking input from the user and validating the them by passing them to class ‘Input validator’.

Steps performed in this class:
1.	Taking input from user for gender of the baby and validating this input by passing this input to InputValidator.validateGender.
2.	Taking input from user for minimum length of name and validating this input by passing it to InputValidator.validateMinimumLength.
3.	Taking input from user for maximum length of name and validating this input by passing it to InputValidator.validateMaximumLength.
4.	Taking input from user for minimum length of name and validating this input by passing it to InputValidator.validateMinimumLength.
5.	Taking input from user for markov model order and validating this input by passing it to InputValidator.validateOrder.
6.	Taking input from user for count of names to be fetched and validating this input by passing it to InputValidator.validateCount.

Passing all the inputs to name generator class i.e. NameGenerator.generateNewNames(minimum length, maximum length, order, count, gender)

**NameGenerator.py:**

This is class where the name is generated and displayed to the user

_BuildMap:_ 
This function accesses the file namesBoys.txt or namesGirls.txt based on the input provided by the user and fetches all the names. Then creates a dictionary with alphabets as keys and their occurrences in the fetched list based on the search filtering.

_GenerateNextChar:_ 
This function picks up the random character and returns the character.

_GenerateNewNames:_
This method internally calls another method of this class ‘BuildMap(order, gender) from which we will receive the dictionary of alphabets and their occurrences in the file of names. 

_Then the below steps are executed for the number of names that we need:_

We will initially fetch the random characters one by one and form a name and check if it is valid. If the name is valid we check if the length of name meets our criteria of minimum length. If so we will print the names. 

**InputValidator.py:**

This class has methods that validates the inputs received from the user. 

_ValidateGender:_ Validates if the user has entered ‘g’ or ‘b’ for gender if not returns false.

_ValidateOrder:_ Validates if the user has entered a value greater than 1 for order if not returns false.

_ValidateMinimumLength:_ Validates if the user has entered a value greater than 1 for minimum length if not returns false.

_ValidateMiximumLength:_ Validates if the user has entered a value less than 20 for maximum length if not returns false.

_ValidateCount:_ Validates if the user has entered a value less than 1000 for count if not returns false.

