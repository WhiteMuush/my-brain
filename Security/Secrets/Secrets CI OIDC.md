Theme: [[Secrets]]

# Secrets CI OIDC

1. **On the cloud side, create a trust relationship with GitLab**:
   - issuer: `https://gitlab.com`
   - audience: the one the cloud expects
   - subject: `project_path:<group>/<project>:ref_type:branch:ref:main`

2. **Give this identity the minimum role it needs.**

3. **In `.gitlab-ci.yml`, request an OIDC token for the job**:

   ```yaml
   .oidc:
     id_tokens:
       OIDC_TOKEN:
         aud: <audience>
   ```

4. **The job exchanges this token for temporary access.**
   No secret is stored in GitLab.

5. **For the GitLab Terraform state, the job token is enough**:

   ```yaml
   variables:
     TF_HTTP_USERNAME: gitlab-ci-token
     TF_HTTP_PASSWORD: $CI_JOB_TOKEN
     TF_IN_AUTOMATION: "true"
     TF_INPUT: "false"
   ```

6. If a secret is still required, create it as a **masked** and **protected** CI variable (protected branches only).

GitHub Actions equivalent:

```yaml
permissions:
  id-token: write
  contents: read
```
