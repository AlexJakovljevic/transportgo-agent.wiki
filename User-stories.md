User stories are separated based on the user:

# Customer

```
Given im logged in as a CUSTOMER
When I go to my info
Then I can see and edit the list of my demands, personal info etc.
```

```
Given im logged in as a CUSTOMER
When I go to my demands
Then I can post a demand with price, location, destination etc. 
```

```
Given im logged in as a CUSTOMER
When I get an offer 
Then I can accept the offer
And sign the contract
```

```
Given im logged in as a CUSTOMER
When I get an offer 
Then I can deny the offer
```

```
Given im logged in as a CUSTOMER
When I go to my inbox
Then I can see all my messages and reply on them
```

```
Given im logged in as a CUSTOMER
When I go to company/other user profile
Then I can send a message to them
```


# Company

```
Given im logged in as a COMPANY 
When I go to demand panel 
Then I can see all demands
```

```
Given im logged in as a COMPANY 
When I go to my vehicle list
Then I can see all available company vehicles/contracts
```

```
Given im logged in as a COMPANY
When I go to the demand panel
And I pick on demand
Then I can send an offer (or respond to the demand)
```

```
Given im logged in as a COMPANY
And i get the offer confirmation
Then i can sign the contract
And assign the vehicle to the contract
```

```
Given im logged in as a COMPANY
When i get the offer denial
Then i can send another offer
```

```
Given im logged in as a COMPANY
When I go to my inbox
Then I can see all my messages and reply on them
```

```
Given im logged in as a COMPANY
When I go to company/other user profile
Then I can send a message to them
```

