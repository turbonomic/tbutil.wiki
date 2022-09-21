NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# TbUtil Issue Key

The "TbUtil" utility requires an unlock key to be supplied before it can be used. This takes the form of a single line of text containing...

- The name or email address of the person to whom it is issued.
- An optional expirey date and time.
- A base64-encoded certificate.

This key is NOT a license in the sense that it confers no specific rights or commitments. We simply use it to allow us to track who is using the tool, to allow us to communicate details of updates etc.

If no issue key is installed, tbutil (and tbscript) will give the following message when executed..

```
**********************************************
*                                            *
*   Please install a valid unlock key file   *
*  You can do this by running the command..  *
*                                            *
*              tbutil unlock                 *
*                                            *
**********************************************
```

## Obtaining a valid key

Please reach out to your Turbonomic field representative or support. They will supply you with a single line of text that includes your name or email address and the key string.

 **Note for Turbonomic employees**: You can obtain the required key when connected to the company VPN by browsing to https://tbutil.s3.eu-west-2.amazonaws.com/issue.html (this redirects to a private IP address so the redirect wont work without the VPN connection).


## Installing the key

Once you have the key string, run the following command:

- `tbutil unlock`

Then copy-and-paste the entire key string (including the email address and key) into the putty window at the prompt "Enter key text:". Then press the return key. When using putty from a windows laptop (with default configuration), you can paste by clicking the right mouse button.

If you are installing one of TbUtil's pre-packaged pods, then you need to run the above command from inside the pod.


## Internals (the fine details)

The tool checks for a valid key as follows..

- First it checks whether the environment variable "TURBO_ISSUE_FILE" has been set. If it has been, then tbutil reads the file who's path is stored in it and uses that as the key. If the file doesn't exist or the key is invalid, a suitable error message is displayed. If the environment variable does not exist, then it continues to ...
- Check whether the file `.tbutilissue` exists in the user's home directory. If it does, the key is read from there and checked. If the check fails, the utility aborts with an error message. If the file doesnt exist then the tool continues to...
- Check whether the file /etc/tbutilissue exists. If it does, the key is read from there and checked. If the check fails, the utility aborts with an error message. If the file doesnt exist then the tool continues to...
- Check whether the environment variable "TURBO_ISSUE_KEY" exists. If it does has been set then it is taken to be a base64 encoded version of the key. The tool tries to decode and check the key. If the decode or check fails the utility aborts with an error message.
- If all the above steps fail, the utility aborts with an error message.
