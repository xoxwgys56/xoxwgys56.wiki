# status code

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
