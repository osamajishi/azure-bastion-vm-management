# Managing a Private Virtual Machine with Azure Bastion

## Objective

Deploy a private Linux virtual machine without a public IP address and manage it securely through Azure Bastion with SSH public key authentication.

## Resources Created

- Virtual machine `internalappvm`, Standard B2s, Ubuntu 24.04 LTS, East US Zone 1
- Virtual network `vnet-eastus-1`, `172.16.0.0/16`
- Workload subnet `snet-eastus-1`, `172.16.0.0/24`
- Bastion subnet `AzureBastionSubnet`, `172.16.1.0/26`
- Azure Bastion host `vnet-eastus-1-bastion`, Premium tier, 2 scale units
- Bastion public IP address `vneteastus1ip304`
- Network security group `internalappvm-nsg`
- ARM template `template.json` at the repository root

## Implementation

### 1. Configure the virtual network subnets

Created `AzureBastionSubnet` alongside `snet-eastus-1` in `vnet-eastus-1` to host the Azure Bastion instance.

![Virtual network subnets](images/03-virtual-network-subnets.png)

### 2. Generate an SSH key pair

Generated a 4096-bit RSA SSH key pair with `ssh-keygen` for authentication to the virtual machine.

![Generate SSH key pair](images/04-generate-ssh-key-pair.png)

### 3. Deploy the private virtual machine

Provisioned `internalappvm` on `snet-eastus-1` with private IP address `172.16.0.4` and no public IP address.

![Internal virtual machine](images/05-internal-virtual-machine.png)

### 4. Review the Bastion host and resources

Confirmed the Bastion host settings, Premium tier configuration, and associated public IP address, and reviewed the resource group resources in East US.

![Bastion host overview](images/02-bastion-host-overview.png)

![Resource group resources](images/01-resource-group-resources.png)

## Validation

Established a browser-based SSH session to `internalappvm` through Azure Bastion using the generated SSH private key, confirming secure management without a public IP address on the virtual machine.

![Connect via Bastion](images/06-connect-via-bastion.png)

## Key Learnings

- Azure Bastion deployment and the dedicated Bastion subnet
- Private virtual machines without public IP addresses
- SSH public key authentication
- Secure browser-based virtual machine management
