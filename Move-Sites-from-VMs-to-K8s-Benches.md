### Prerequisites

Following need to be part of your image.

- rsync
- ssh

### Move Site from VM

Use script `https://raw.githubusercontent.com/castlecraft/custom_containers/main/scripts/migratevm.py`.

Create `Bench Command` as follows:

- **Bench**: `erpnext-client-sites`
- **Job Name**: `move-vm01prd`
- **Namespace**: `erpnext`
- **Sites PVC**: `client-sites-erpnext`
- **Image**: `012345678912.dkr.ecr.us-east-1.amazonaws.com/custom:0.0.3`
- **Args**: `curl https://raw.githubusercontent.com/castlecraft/custom_containers/main/scripts/migratevm.py > sites/migratevm.py && python sites/migratevm.py --dbaas --vm-user=ubuntu --vm-host=ec2-1-23-45-6.compute-1.amazonaws.com --db-host=database-1.example.us-east-1.rds.amazonaws.com --db-root-user=root --db-root-password='Se<reT' --bench-dir=/home/ubuntu/frappe-bench --site=vm01prd.example.com --keyfile-path=/home/frappe/frappe-bench/sites/id_rsa --no-pause --clear-db-host --dest-dir=vm01prd.dest.com`
- **Commands**: `["bash", "-c"]`


### Migrate site

Create `Bench Command` as follows:

- **Bench**: `erpnext-client-sites`
- **Job Name**: `migrate-vm01prd`
- **Namespace**: `erpnext`
- **Sites PVC**: `client-sites-erpnext`
- **Image**: `999700717188.dkr.ecr.us-east-1.amazonaws.com/custom:0.0.3`
- **Args**: `bench --site vm01prd.dest.com migrate`
- **Commands**: `["bash", "-c"]`

Note: Create/Update Ingress to expose site to public.
