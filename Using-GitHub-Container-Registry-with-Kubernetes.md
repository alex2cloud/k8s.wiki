## Authenticating with a personal access token (classic)
1. Create a new personal access token (classic) with the appropriate scopes for the tasks you want to accomplish. If your organization requires SSO, you must enable SSO for your new token.

> Select the read:packages scope to download container images and read their metadata.
> Select the write:packages scope to download and upload container images and read and write their metadata.
> Select the delete:packages scope to delete container images.

2. Save your personal access token (classic). We recommend saving your token as an environment variable.
`export CR_PAT=YOUR_TOKEN`
3. Using the CLI for your container type, sign in to the Container registry service at ghcr.io.

`$ echo $CR_PAT | docker login ghcr.io -u USERNAME --password-stdin`
`> Login Succeeded`

## Use token in K8s
**1. Create ".dockerconfigjson"**

`echo -n "username:<accessToken>" | base64`

`dXNlcm5hbWU6PGFjY2Vzc1Rva2VuPg==`

`echo -n  '{"auths":{"ghcr.io":{"auth":"dXNlcm5hbWU6PGFjY2Vzc1Rva2VuPg=="}}}' | base64`

`eyJhdXRocyI6eyJnaGNyLmlvIjp7ImF1dGgiOiJkWE5sY201aGJXVTZQR0ZqWTJWemMxUnZhMlZ1UGc9PSJ9fX0=`

**2. Create Secret**

`cat <<EOF | k apply -f -`

`kind: Secret`

`type: kubernetes.io/dockerconfigjson`

`apiVersion: v1`

`metadata:`

  `  name: dockerconfigjson-github-com`

`data:`

  `  .dockerconfigjson: eyJhdXRocyI6eyJnaGNyLmlvIjp7ImF1dGgiOiJkWE5sY201aGJXVTZQR0ZqWTJWemMxUnZhMlZ1UGc9PSJ9fX0= (encoed from previous step)`
