# README

## Step 1: Build and Run the Docker Container

```shell
docker build -t f26-devops-final .
docker run -d --name f26-devops-final -p 3000:3000 f26-devops-final
```

## Step 2: Configure the Ansible Inventory

```shell
[app]
localhost ansible_connection=local
```

## Step 3: Install the Playbook

```shell
ansible-playbook -i inventory.ini deploy.yml
```

## Step 4: Verify the app with curl

```shell
curl -i http://localhost:3000/
```
Then

```shell
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com/"}'
```