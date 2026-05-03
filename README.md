# multik8s

Create a file `.env.prod`:
```
EMAIL_ADDRESS=your-email@example.com
KUBECONFIG=/home/user/Downloads/multik8s-cluster-kubeconfig.yaml
```

For `EMAIL_ADDRESS`, put your email address. This will be used to send emails about SSL certificates renewing.

Then run `./deploy.sh`, which will set up:
 * ingress controller
 * cert manager
 * resource limits for the above
 * settings recommended by digitalocean readiness check
 * cert prod issuer

Your k8s cluster is now ready to deploy apps to, and they can use HTTPS more easily!
