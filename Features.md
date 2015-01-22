
## Basic features

    Background:
    Given The kata 'assert-true' exists
    The 'assert-true' code to execute is
    """
    function assert-true() { return true; }
    """
    And The 'assert-true' kata's objective is 'Assert that the function assert-true always returns true.'

    Scenario: User starts the kata
    Given the kata 'assert-true' was never started
    When I launch the kata 'assert-true'
    Then I should see 'Objective: Assert that the function assert-true always returns true.'
    And I should be prompth to enter the phpunit code

    Scenario: User inputs a valid input
    Given The kata 'assert-true' is started
    And I fill the following code
    """
    $this->assertTrue(assert-true());
    """
    When I hit the next stage trigger
    Then I should see a 'passing' test
    And The following message should be visible 'Congratulation, the kata was successfull'

    Scenario: User inputs a failing input
    Given The kata 'assert-true' is started
    And I fill the following code
    """
    $this->assertFalse(assert-true());
    """
    When I hit the next stage trigger
    Then I should see a 'failing' test
    And The following message should be visible 'Failed asserting the true equals false'

    Scenario: User do not calls the kata method
    Given The kata 'assert-true' is started
    And I fill the following code
    """
    $this->assertTrue(true);
    """
    When I hit the next stage trigger
    Then I should see a 'failing' test
    And The following message should be visible 'Failed asserting that the 'assert-true' method was called'

