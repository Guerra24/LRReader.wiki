This process has been automated through the new installer, please use that instead!

## Installing Certificate

Due to how UWP works a certificate is required for installation when developer mode is disabled. Installing is very straightforward.

1. [Download the cert file](https://s3.guerra24.net/cert/Guerra24-23-5-2020.cer)
2. Open It.
3. In the window, click **Install Certificate**.

<img src="https://s3.guerra24.net/projects/lrr/docs/install_cert_1.png"  width="400">

4. Select Local Machine (Admin Required).

<img src="https://s3.guerra24.net/projects/lrr/docs/install_cert_2.png"  width="400">

5. Select **Place all certificates in the following store**, then click **Browse**.

<img src="https://s3.guerra24.net/projects/lrr/docs/install_cert_3.png"  width="400">

6. Select **Trusted People**, OK, then Next.

<img src="https://s3.guerra24.net/projects/lrr/docs/install_cert_4.png"  width="400">

7. Click finish and it's done!

<img src="https://s3.guerra24.net/projects/lrr/docs/install_cert_5.png"  width="400">

If you want to check if the cert installed properly, open it again and it should appear like this.

<img src="https://s3.guerra24.net/projects/lrr/docs/install_cert_6.png"  width="400">

## Uninstalling Certificate

If you want to remove the certificate.

1. Open `certmgr.msc`

<img src="https://s3.guerra24.net/projects/lrr/docs/uninstall_1.png"  width="400">

2. Select **Trusted People > Certificates**

<img src="https://s3.guerra24.net/projects/lrr/docs/uninstall_2.png"  width="400">

3. Right click the certificate, delete.

<img src="https://s3.guerra24.net/projects/lrr/docs/uninstall_3.png"  width="400">

4. That's it!