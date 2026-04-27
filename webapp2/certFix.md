NAMESPACE: prod2
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
- helm create webapp1
- helm install mywebapp-release webapp1/
- kubectl get all

- helm upgrade mywebapp-release webapp1/ --values webapp1/values.yaml
- helm ls 

prod2
myhelmapp2
I766003@C6H7VM0V6D working-ingress-v1-logging % kubectl get pods -n prod2
NAME                          READY   STATUS        RESTARTS   AGE
myhelmapp2-74c699645b-jjdz9   1/1     Running       0          8s
myhelmapp2-74c699645b-xgnfd   1/1     Terminating   0          50m
I766003@C6H7VM0V6D working-ingress-v1-logging % clear
I766003@C6H7VM0V6D working-ingress-v1-logging % kubectl describe clusterissuer letsencrypt-issuer
Name:         letsencrypt-issuer
Namespace:    
Labels:       <none>
Annotations:  <none>
API Version:  cert-manager.io/v1
Kind:         ClusterIssuer
Metadata:
  Creation Timestamp:  2025-08-12T15:51:43Z
  Generation:          1
  Resource Version:    22997
  UID:                 6bb86c96-e9bf-4d0e-894b-8de14d840627
Spec:
  Acme:
    Email:  danielyang691@gmail.com
    Private Key Secret Ref:
      Name:  letsencrypt-issuer-key
    Server:  https://acme-staging-v02.api.letsencrypt.org/directory
    Solvers:
      http01:
        Ingress:
          Class:  nginx
Status:
  Acme:
    Last Private Key Hash:  gla0a0OBZfoKFqwauS8ZbqEoXab7P9qmv6sfc+9Fbr0=
    Last Registered Email:  danielyang691@gmail.com
  Conditions:
    Last Transition Time:  2025-08-12T15:51:59Z
    Message:               The ACME account was registered with the ACME server
    Observed Generation:   1
    Reason:                ACMEAccountRegistered
    Status:                True
    Type:                  Ready
Events:
  Type     Reason         Age    From                         Message
  ----     ------         ----   ----                         -------
  Warning  ErrInitIssuer  7m21s  cert-manager-clusterissuers  Error initializing issuer: Get "https://acme-staging-v02.api.letsencrypt.org/directory": dial tcp: lookup acme-staging-v02.api.letsencrypt.org: i/o timeout

The cert-manager ClusterIssuer can't reach Let's Encrypt's staging server due to network connectivity issues. This could
   be:

  1. Network policy blocking external traffic
  2. Firewall restrictions
  3. DNS resolution issues
  4. Corporate proxy/firewall

  Check network connectivity from the cert-manager pod:

  kubectl exec -n cert-manager deployment/cert-manager -- nslookup acme-staging-v02.api.letsencrypt.org
  kubectl exec -n cert-manager deployment/cert-manager -- wget -T 10 -O-
  https://acme-staging-v02.api.letsencrypt.org/directory

  If you're behind a corporate firewall/proxy, you may need to configure cert-manager with proxy settings or allow
  outbound HTTPS traffic to Let's Encrypt servers.

