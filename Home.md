# Temporary Documentation Collection

## Scenarios

⚠️ *Those are not automatic tests, just text in a similar format, while we collect them and evaluate the testing strategy.*

### Creating Request for Another User

> NOTE: same is true when editing/updating a Request

#### For category inspectors
```gherkin
When I am Inspector of a Category
  And I create a new Request for this Category
Then I see a 'Requester' User-Selector
  And the User-Selector is prefilled with my Name
  And I can search for, find and select a Requester
  And I can search for, but NOT find and NOT select a non-Requester
```

#### Not as a requester only
```gherkin
When I am Requester of a Category
  And I create a new Request for this Category where I am not Inspector
Then I do NOT see a 'Requester' User-Dropdown
```

#### Not as inspector of different category
```gherkin
When I am Inspector of a Category
  And I create a new Request for a Category where I am not Inspector
Then I do NOT see a 'Requester' User-Dropdown
```


## Schema Notes

- there is `room.general` but not `building.general`?