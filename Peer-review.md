## Peer review: Flow Time

Our team (Reservation system for dog agility training ground) chose to review Flow Time. We got a .zip from the Flow Time team with the version of their project to review.

***

### Code review

Pull the code from the source code repository, build it and analyze the source code. List found bugs, design issues, antipatterns, inefficient code, etc.

**UX comments** 
   * **Registration page**  
   There are no visible error messages/prompts when registering with empty fields or short password. It seems that a password should be at least 6 characters long. One of our team members tried to register with a shorter password than that and the registration page only refreshed itself. It was a bit confusing whether the user was registered or not.  
   * **Language**  
   It looks like the main development of the site is made in English, however the intro page had Estonian text which seemed a bit as inconsistency.  
 
   * **Admin panel**  
   We were able to register as regular users but as there is not much to see or do right now then we wanted to test the admin page. It was confusing how to make an admin account or get access to one but in the end we realized that it was possible to login with the same account as mentioned in release notes.  

   We were unable to create a new scenario. As we later found out, the problem was caused by a JavaScript file. The page was trying to import `<script src="/js/scenario.js"></script>` but actually `<script src="/js/scenariojs.js"></script>` was needed. After modifying the script name we were able to add inventories and create a new scenario. However, after clicking "Add" we saw some kind of RouteError page, but the scenario was added after all.  

   When creating a new inventory we were unable to delete a question after adding it, no matter what type of question. On the same page when clicking on "Show questions", then it shows the questions (hardcoded at the moment) and every time when clicking on "Show questions", it adds the same questions to the end of the last list. After inspecting the code it seems this fault originates from a file named creatingquestions.js where clicking on .send-btn adds a new div after the last div. When clicking on "Add" button, then "NotFoundHttpException in RouteCollection.php" error is showed but the inventory is created. It is possible to create an inventory with blank input fields which is not quite reasonable. When trying to create an inventory without questions an alert comes up saying there is no Internet connection, should be a better error message. Also when you add a new question (for example a multiple choice one) to the inventory, in the text field where you can enter the question the cursor should start blinking to indicate that the user can now enter text in the field. 

   When the user wants to delete an inventory, it would be nice if a confirmation dialog was displayed. The confirmation dialog is also not displayed when deleting a user. It's a nice addition. 

**Code**  
   * **HTML validation**  
   On the front page there is somehow `<body>` tag inside another `<body>` tag. There can be only one `<body>` tag in HTML.  
   
   On login page `<button class="btn btn-default"type="submit">Login</button>` is missing a space between `class` and `type` attributes. `<input type="checkbox" class="form-control2" name="remember"> Remember Me</input>` does not need the `</input>` tag. It is also possible to add a `value="Remember me"` attribute.  

   On intro page the page source somehow shows that there are scripts before `<!DOCTYPE html>` which is not a good practice. Also, it seems that those scripts are the same as in `creatingquestions.js`, so it would be easier to import that file. `<div class="container">` is missing the closing `</div>`.  


   On samples page all buttons have "The element button must not appear as a descendant of the a element." error. When editing a sample there is such code as 
   ```
   <label for="available_from">Available from:</label>
   <input name="available_form" type="date" value="2015-11-13">
   ```
   The second line should probably have `name="available_from"` and also an id added `id="available_from"` like the `id=available_until`. Otherwise there is "The for attribute of the label element must refer to a non-hidden form control." error.  

   On scenarios page all buttons have "The element button must not appear as a descendant of the a element." error. The page source is showing again some scripts before `<!DOCTYPE html>`. `<div id="output" hidden="true">0</div>` should be `<div id="output" hidden>0</div>` in HTML5.  

   On inventories page all buttons have "The element button must not appear as a descendant of the a element." error. The page source is showing again some scripts before `<!DOCTYPE html>`. The form is missing the closing `</form>` tag, probably `{!! Form::close() !!}` is missing from template.  

    On user profiles page all buttons have "The element button must not appear as a descendant of the a element." error.

   * **JavaScript comments**  
       * **creatingquestions.js**  
          There is two `$(document).ready()`, everything could be written into one.

          It is better to use for-loop in `addMultiple()` method to create cells. There are also duplicates of `btn.className` and `btn.value`. Variables `var ans` and `var t` are unused.

          It is better to use for-loop in `add3D()` and `addTextField()` methods to create cells.

          In `addMultiple()`, `add3D()` and `addTextField()`methods `btn.onclick` does not end with semi-colon. In those methods variable `var current` is unused.
          
          Here `success` does not use response, so there is no need for that. It is in `$(document).ready()` method where `$('.submit').click()` is called.
          ```javascript
            $.ajax({
               url: 'ajax_submit.php',
               type: "post",
               data: {'text':document.getElementById("text").value,
                      'description':document.getElementById("description").value,
                      'language':document.getElementById("language").value,
                      'array':array,
                      '_token': $('input[name=_token]').val()
               },
               success: function (response) {
                   window.location='{{ url("admin/menu/inventories") }}';
               },      
               error: function(){
                   alert("Puudub internetiühendus");
               }
            });
           ```
     
         In `populate()` method in else-if part the variable `j` in for-loop is not defined (no `var j`). Variable `newdiv`is defined twice. `var required` and `var inventory` are unused.
         
         Method `hideShow()` is not used anywhere.  

         `var idcounter` is unused.

         In `$('.submit').click` method there is unused variable `var valikud`, its name is also in Estonian.

       * **scenariojs.js**  
         It is better to use for-loop in `addTable()` method to create cells.

         Here `success` does not use response, so there is no need for that. It is in `$(document).ready()` method where `$('.submit').click()` is called.
          ```javascript
            $.ajax({
            url: 'ajax_submit.php',
            type: "post",
            data: {
                'name': document.getElementById("name").value,
                'description': document.getElementById("description").value,
                'language': document.getElementById("language").value,
                'array': array,
                '_token': $('input[name=_token]').val()
            },
            success: function () {
                window.location = '{{ url("admin/menu/scenario") }}';
            },
            error: function () {
                alert("Error: database");
            }
           });
           ```

         In `addTable()` method `btn.onclick` does not end with semi-colon and also the same problem as the one above with `success` using respone. 

   * **PHP comments**  
    The only php code fault we found is the following one: the `die` part is unreachable code and you don’t need anything after the return. 
   ```
   public function post() {
      // Getting all post data
      if(Request::ajax()) {
         $data = Input::all();
         return view('inventory.ajax_request');
         die;
      }
   }
   ```

   Also one thing to add might be the else branch for error handling or the exit outside the `if` in the above example. If a request is not ajax, then it should die. 

   We also saw in the nonfunctional requirements the following requirement:
   ```
   2-level access to data. 
   Authenticated users answers cannot be tied to their data. 
   Every password is hashed and salted in the database.
   ```
   Password encryption is good, but if you truly want to make it so that the user data (questions, answers) cannot be tied to users you need to implement SSL encryption (HTTPS instead of HTTP). Otherwise people can just intercept packages that other users are doing with the application. 

***

### Installation test

We followed the [guide](https://github.com/JHorm/FlowTime/wiki/Build-process-and-deployment#setup-process-locally) to run the site locally and did not face any problems on Windows. However, on Ubuntu `composer install` showed an error: `"Your requirements could not be resolved to an installable set of packages."`. When running `php artisan serve` it showed the front page but it was not possible to register or login. 

***

### Acceptance test 

Taking requirements into account, go through the functionality of the application and verify whether it corresponds to the requirements. Make sure what features are supposed to work in the version you are conducting tests upon, you might need to communicate with the reviewed team for this.

Everything seems to be working according to the release notes of iteration 2 and iteration 3. Nevertheless we found two faults. We couldn't seem to access the researcher view and when we archived a sample, it wasn't understandable where the archived sample now was. 