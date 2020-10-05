Qubinode v3 will use ansible runner service. 

## Deployment options 

**development mode**
development mode will run ansible runner on a vm as a service. 

**prod mode**
will run ansible runner in a container 

## Verification 
Check that anisble playbooks exist in ansible runner 
```
curl -k -i https://localhost:5001/api/v1/playbooks -X GET
```

## Links: 
[ansible-runner-service](https://github.com/ansible/ansible-runner-service)
