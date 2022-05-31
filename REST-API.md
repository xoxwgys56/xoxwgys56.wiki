# status code

see [list-of-HTTP-status-codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes#4xx_Client_errors) in wikipedia.

## 🫵🏻 GET

retrieve something

### 🟢 positive

- 200: succeed retrieved

### 🔴 negative

- 400: invalid request
- 404: no such resource

## 🎉 POST

create new resource

### 🟢 positive

- 201: succeed create

### 🔴 negative

- 400: failed creation

### read more

- [is-it-ok-return-http-status-404-in-the-post](https://stackoverflow.com/questions/44915255/is-it-ok-return-http-status-404-in-the-post)


## 👛 PUT

update exist resource

### 🟢 positive

- 200: succeed updated
- 201: put method create new resource

### 🔴 negative

- 400: failed update

### Read more

- [should-a-restful-put-operation-return-something](https://stackoverflow.com/questions/797834/should-a-restful-put-operation-return-something)

## 💥 DELETE

destroy exist resource

### 🟢 positive

- 202: succeed removed (destroy request is accepted)

### 🔴 negative

- 404: resource not found
- 410: resource already removed

# Cases

## PUT with empty body

according to stackoverflow [is-an-http-put-request-required-to-include-a-body](https://stackoverflow.com/questions/1233372/is-an-http-put-request-required-to-include-a-body). specified `Content-Length: 0`