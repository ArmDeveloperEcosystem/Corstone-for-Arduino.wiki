# Getting Started with Corstone for Arduino

## Requirements

 * [AWS account](https://aws.amazon.com/)
   * If you don't have an AWS account, you can follow the AWS ["How do I create and activate a new AWS account?"](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/) guide to create an AWS account.
 * SSH client
 * VNC client

## Creating Arm Virtual Hardware instance on AWS EC2

You can [register for Free AWS EC2 CPU Credits](https://www.arm.com/company/contact-us/virtual-hardware) to try out Arm Virtual Hardware on AWS.

1. Open [AWS Marketplace](https://aws.amazon.com/marketplace/search/results?x=24&y=20&searchTerms=Arm+Virtual+Hardware) and search for `Arm Virtual Hardware`.
1. Click on `Arm Virtual Hardware` to open the product page.
1. Click the `Continue to Subscribe` button to active the product.
1. Read the *Terms and Conditions*.
1. If you agree with the Terms and Conditions, click the `Accept Terms` button.
1. Click the `Continue to Configuration` button 
1. Click the `Continue to Launch` button.
1. In the `Key Pair Settings` settings, select an existing or create a new key pair.
   1. **Note:** The EC2 key pair will be used to securely access the AWS EC2 instance over SSH.
1. Click the `Launch` button to start the EC2 instance.

**Note:** AWS will charge you by the hour while the EC2 instance is running. You can stop the EC2 instance by visiting the [EC2 Console](https://console.aws.amazon.com/ec2/home), selecting the instance, click the `Instance State` dropdown menu -> `Stop instance` menu entry.

## Connecting to the AVH EC2 Instance with SSH

1. Go to your [EC2 Console](https://console.aws.amazon.com/ec2/home) to access the instance.
1. Using the checkbox, select the EC2 instance you wish to access.
1. Then copy the "Public IPv4 DNS" value for the instance. This value will be used to SSH into the instance in the next step.
1. SSH into the instance from a terminal on your computer
```
ssh  -i <path/your/pair/key.pem> ubuntu@<Public IPv4 DNS>
```

## Setting up Corstone for Arduino

1. Run: `git clone https://github.com/ArmDeveloperEcosystem/Corstone-for-Arduino.git`
1. Run: `cd Corstone-for-Arduino`
1. Run: `./setup.sh` to:
   1. Install the Arduino IDE
   1. Install the arduino-cli
   1. Download and compile the Open IoT SDK
   1. Configure Corstone for Arduino
1. **Note:** the previous step will take a few minutes to complete.

## Connecting to the AVH EC2 Instance with SSH + VNC

1. Go to your [EC2 Console](https://console.aws.amazon.com/ec2/home) to access the instance.
1. Using the checkbox, select the EC2 instance you wish to access.
1. Then copy the "Public IPv4 DNS" value for the instance. This value will be used to SSH into the instance in the next step.
1. SSH into the instance from a terminal on your computer
```
ssh  -i <path/your/pair/key.pem> -L 5901:localhost:5901 ubuntu@<Public IPv4 DNS>
```
1. Configure a VNC password using `vncpasswd`
   1. The "view-only password" does not need to be configured.
1. Enable the VNC server: `sudo systemctl enable vncserver@1.service`
1. Start the VNC server: `sudo systemctl start vncserver@1.service`
1. Using a VNC client connect to `localhost:5901`
   1. **Note:** the VNC server on the AVH instance is accessed via an SSH tunnel.

## Next steps

 1. Blink Virtual LED

## Additional Resources

 * [Arm Virtual Hardware - Infrastructure - AWS Marketplace](https://arm-software.github.io/VHT/main/infrastructure/html/index.html#AWS)
 * [Arm Virtual Hardware - Connect to the EC2 Instance](https://arm-software.github.io/VHT/main/infrastructure/html/run_ami_local.html#connect)
