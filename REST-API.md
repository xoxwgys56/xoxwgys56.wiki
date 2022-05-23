# status code

## 🫵🏻 get

### 🟢 positive

- 200: succeed retrieved

### 🔴 negative

- 400: invalid request
- 404: no such resource

## 🎉 create

### 🟢 positive

- 201: succeed create

### 🔴 negative

- 400: failed creation


## 👛 put

### 🟢 positive

- 200: succeed updated
- 201: put method create new resource

### 🔴 negative

- 400: failed update

### Read more

- [should-a-restful-put-operation-return-something](https://stackoverflow.com/questions/797834/should-a-restful-put-operation-return-something)

## 💥 delete

### 🟢 positive

- 202: succeed removed (destroy request is accepted)
