Step 1: Create VPC Peering Connection
Go to VPC Dashboard in the AWS Console.

In the left-hand menu, click “Peering Connections”.

Click “Create Peering Connection”.

Fill the form:

Name tag: Developer <> Finance

VPC Requester (Your VPC):

Choose Developer VPC.

VPC Accepter:

If same account, select Finance VPC from dropdown.

If another account, choose “Another account” and enter the Account ID + VPC ID.

Click “Create Peering Connection”.

Step 2: Accept the Peering Request
If the accepter VPC is in the same account:

Go back to Peering Connections list.

Select the new connection (state will be "Pending Acceptance").

Click Actions > Accept Request.

If the accepter VPC is in a different account:

Log in to the other account, go to VPC > Peering Connections, find the request, and accept it.

Step 3: Update Route Tables
This step is essential to allow traffic between the two VPCs.

For Developer VPC:
Go to VPC > Route Tables.

Find the route table associated with the Developer VPC’s subnets.

Select it → Click Routes > Edit routes > Add route.

Destination: Finance VPC CIDR block (e.g., 10.2.0.0/16)

Target: The newly created Peering Connection.

Save the route.

For Finance VPC:
Go to VPC > Route Tables.

Find the route table associated with the Finance VPC’s subnets.

Select it → Click Routes > Edit routes > Add route.

Destination: Developer VPC CIDR block (e.g., 10.1.0.0/16)

Target: The same Peering Connection.

Save the route.

Step 4: Update Security Groups (Optional but Recommended)
To allow traffic between the VPCs (e.g., ping, SSH, HTTP), update security group rules:

For Developer VPC:
Go to EC2 > Security Groups.

Find the security group attached to your instances.

Add inbound rule:

Type: e.g., SSH or All Traffic (for testing only)

Source: CIDR of Finance VPC

For Finance VPC:
Same steps, but allow traffic from the Developer VPC CIDR.

✅ Validation
Launch an EC2 instance in each VPC.

Try to ping or SSH between them using private IPs.
