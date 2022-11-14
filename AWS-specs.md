AWS specs - are cloud builder, so the images are building directly on the cloud and stays there. That means the only thing you will need is to specify the creds for packer, setup the AWS project and you're ready to go and build your first image.

In general you will not need any special configs in AWS and if you build with admin "full access" rights you should be good. But in case you want to use minimal rights - you can create `image-builder` policy with those rights to allow packer to build the image:
```
ec2:GetPasswordData
ec2:TerminateInstances
ec2:CreateTags
ec2:CreateImage
ec2:RunInstances
ec2:StopInstances
ec2:CreateKeyPair
ec2:DeleteKeyPair
ec2:DescribeImages
ec2:DescribeInstances
ec2:DescribeVpcs
ec2:DescribeRegions
ec2:DescribeSubnets
ec2:DescribeSecurityGroups
ec2:DescribeVolumes
```