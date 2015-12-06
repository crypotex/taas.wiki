During our project development, we test major part of the functionality, which we implement. Currently we have 2 types of tests implemented:

***

### Django tests

We use these tests mostly for the back end. These tests are more powerful than unit tests, because they can interact with application as a user, test HTTP requests and responses. Example of Django test, which is testing that user can login, go to the user account modification page and update his first name:

```
def test_logged_in_user_can_update_his_first_name(self):
    self.client.login(username=self.user.email, password='isherenow', follow=True)

    data = {
        'first_name': 'Test',
        'last_name': self.user.last_name,
        'phone_number': self.user.phone_number,
    }
    response = self.client.post(self.update_url, data)
    self.assertRedirects(response, expected_url=self.update_url)

    user = User.objects.get(email=self.user.email)
    self.assertEqual(user.first_name, 'Test')
```

***

### Selenium tests

These tests we user mostly for testing our front end. They test that buttons are clickable, pages can be loaded, text can be submitted. For example, here we test that user can register with valid registration data:
```
    def test_user_can_register_with_valid_data(self):
        self.go_to_registration()
        self.fill_the_registration_fields()

        # Terms and conditions not yet in develop branch
        # self.selenium.find_element_by_id("terms").click()
        self.selenium.find_element_by_class_name("form").submit()
        self.assertIn("Tartu Agility Playground", self.selenium.title)
        self.selenium.find_element_by_xpath(
            '//ul/li[text() = "User has been successfully registered."]')
```

***

By the end of the iteration 3 we wrote 100 tests, which run with our Continuous Integration tool.
By the end of the iteration 4 we wrote 104 tests, which run with our Continuous Integration tool.

### Run tests locally

To run tests locally follow steps on our [Tartu Agility Arenguselts](http://taas.readthedocs.org/en/latest/developer/guide.html) documentation web page.
