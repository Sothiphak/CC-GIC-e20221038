# Cloud Lab 7 Submission — API Gateway and DynamoDB


- **Student name:** Sopheap Sothiphak
- **Student ID:** e20221038
- **Learner Lab user name:** voclabs/user5623366=SOPHEAP_SOTHIPHAK
- **Date completed:** 25 December 2026

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

The `Fruits` table is *Active*, with partition key `Name` and sort key `Color`.

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

The three items written by `populate_table.py`: Apple/Red, Apple/Green and Lemon/Yellow.

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

`FruitsAPI` has `POST` on `/fruit` and `GET` on `/fruit/{name}`.

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

The template turns the path and query parameters into a `GetItem` request.

## 5. POST /fruit

![POST request](images/05-post-request.png)

`add_fruit.py` adds Grapes/Green, then reads it back.

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

`get_fruit.py` returns the Apple/Red item with its flavor, Sweet.

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

The API is deployed to stage `v1`; the Invoke URL is shown.

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?

   The primary key of this table is composite: the partition key `Name` plus the sort key `Color`. Only the combination has to be unique. `Apple / Red` and `Apple / Green` share a partition key but have different sort keys, so they are two different items.

2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.

   The method type and the integration HTTP method are separate things. `GET` is what my client sends to API Gateway, to read a fruit. DynamoDB's API expects every action, including reads such as `GetItem`, as an HTTP `POST` with a JSON body. So API Gateway receives the `GET` and sends a `POST` to DynamoDB.

3. What does a mapping template do? Use your GET template as the example: where does each value come from?

   A mapping template converts a request from the format the client sends into the format the backend expects. In my GET template, `TableName` is the fixed text `Fruits`. `Name.S` comes from `$input.params('name')`, the path parameter (`Apple` in `/fruit/Apple`). `Color.S` comes from `$input.params('color')`, the query parameter (`Red` in `?color=Red`). The `S` tells DynamoDB the value is a string.

4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?

   The request returned HTTP status 200, but the body was not a fruit. It was a DynamoDB `ValidationException`: "The AttributeValue for a key attribute cannot contain an empty string value. Key: Color". Without `color`, `$input.params('color')` is empty, and `GetItem` needs both parts of the primary key. Marking the parameter *Required* did not block the request because no request validator was enabled on the method. The status is 200 because the integration passes DynamoDB's error body through with the default 200 response.

5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

   Advantage: there is no server or function code to write, patch or pay for while idle, and there is one less hop, so no Lambda cold start. Limit: mapping templates can only do simple transformations, so business logic, detailed validation and clean response or error formatting are hard. Here the client receives DynamoDB's raw format, such as `{"S": "Sweet"}`.


## Problems and how I solved them (optional)

`get_fruit.py` returned `Value null at 'key'`. I had saved the POST mapping template (with `Item`) on the GET method, and POST had no template. I put each template on its own method. The GET **Test** tab then returned the fruit while the Invoke URL had not worked, so I deployed to `v1` again and the script succeeded.

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

An AI assistant suggested that the live stage was still serving an older version. It ran the GET test and redeployed `v1` in my console. I checked the fix by running `get_fruit.py`, which returned Apple / Red / Sweet.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
