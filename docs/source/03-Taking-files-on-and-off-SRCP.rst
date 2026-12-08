.. _data-transfer:

Taking files in and out of the SRCP
================================

Overview
--------

The SRCP platform enforces strict controls and full auditing of all files moved in and out to: 

- Protect participant confidentiality 
- Prevent unauthorised data removal 
- Prevent unauthorised or unsafe files entering the system 

Users **cannot access their project folders directly from outside the SRCP**. All file transfers must go through a controlled triage process handled by a Data Manager.

All analysis must be conducted within the SRCP. Only **minimal, finalised, summary-level (aggregate) results or final code** may be taken out. Individual-level data can never be removed under any circumstances. 

Only data and code that you have permission to use can be brought into the SRCP. Individual level data cannot be brought into the SRCP. 

Files are moved in and out of the SRCP **using SFTP** (SSH File Transfer Protocol) and requires an SFTP client to be set up on your local computer - see below.

Taking Files Off the SRCP
-------------------------
Requirements for files to be taken out
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
All files taken out of the SRCP are reviewed by a Data Manager before being released 

Files taken out of the SRCP must: 

- Contain summary (aggregate) results only. 
- Contain no individual-level data. 
- Contain no participant or sample IDs. 
- Have clear labels/descriptions for all results (e.g. explanation of column names). 
- Mask small counts (any count below 10 must be suppressed or masked) and prevent small counts from being derived. 
- Include residual degrees of freedom alongside regression coefficients. 
- Be limited to final results or code for writing up a paper. If further analysis is needed, this must be done within the SRCP. Wherever possible, avoid exporting large numbers of intermediate files. Repeated requests for revised results may be declined. 

Additional file format requirements: 

- Binary files cannot be taken out – convert the data to another format. 
- Excel spreadsheets must be converted to CSV format. 
- PDFs should be converted to images (e.g. .png) 

.. _info-out:
Information required for files to be taken out
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Please provide the file name and location of the files (note files in your ``/srv/home/<userid>`` folder are not accessible by Data Managers) 

For data files to be approved, explain how the data is: 

- Relevant to your research and minimal, finalised, summary-level (aggregate) results 
- Generated, including a description of all fields, coefficients and columns in the data. Explain how any graphs and figures were created. 
- At an aggregate level and not related to individuals 

For code to be approved, explain how the the code: 

- Is relevant to your research and is the final version 
- Does not contain a machine learning model

How to request files to be taken out
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This information can be provided when opening a new request `here <https://mrc-epid-dmt.atlassian.net/servicedesk/customer/portal/6/group/30>`__

A note on machine learning models
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
While developing machine learning (ML) models offers significant opportunities, removing trained models from the SRCP poses disclosure risks that are not yet fully addressed by existing guidance. Unlike conventional statistical outputs, ML models are a relatively new research output with less well-understood potential to reveal individual-level information, and there is limited consensus on how to assess and mitigate these risks once models leave the SRCP. As best practice continues to evolve, our interim policy is to generally prohibit removing trained ML models from the SRCP unless there is compelling evidence that they do not present disclosure risk. Model performance metrics and hyperparameters may be released subject to standard output checking.

Taking Files Into the SRCP
----------------------------
Requirements for files to be taken in
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
All files taken into the SRCP are reviewed by a Data Manager before being moved into your project folder. 

Files taken into the SRCP must: 

- Be relevant to your research. 
- Be authorised for use in your research question (if not publicly available). 
- Contain aggregate-level data only and not relate to individuals. 

Additional file format requirements: 

- Binary files cannot be brought in – convert the data to another format. 
- Excel spreadsheets must be converted to CSV format. 
- PDFs should be converted to images (e.g. .png) 

.. _info-in:
Information required for files to be taken in
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Please provide the file name and location of the files. 

For data files to be approved, explain how the data is: 

- Relevant to your research 
- Approved for use in your research question (if not publicly available) 
- At an aggregate level and not relate to individuals 

For code to be approved, explain how the following requirements are met: 

- The code must be relevant to your research 
- The source must be reputable

How to request files to be taken in
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This information can be provided when opening a new request `here <https://mrc-epid-dmt.atlassian.net/servicedesk/customer/portal/6/group/30>`__

The SRCP Triage System
----------------------

Each user is assigned a personal **triage area**, accessible externally via SFTP. 

There are two folders: 

1. Upload folder – for approved files entering the SRCP
2. Download folder – for approved files leaving the SRCP 

Important: 

- You cannot move files directly between your triage area and your project folder. 
- Only a Data Manager can transfer files between these areas. 
- You must notify a Data Manager when files are ready for review. 
- Once approved, files are transferred and immediately available. 

.. figure:: ../../images/file-triage.png
  :scale: 70 %
  :alt: SRCP file triage process

Summary of process for downloading (taking out) files
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. A user wishes to take out some files from the SRCP
2. They notify a `Data Manager <https://mrc-epid-dmt.atlassian.net/servicedesk/customer/portal/6/group/30>`__ with the :ref:`info-out`
3. The Data Manager inspects the file(s) and confirms that it meets the requirements
4. The Data Manager copies the file from the user’s project folder to their “download” triage folder and notifies the user
5. The user connects to their “download” triage folder using SFTP and downloads the file

Summary of process for uploading (bringing in) files
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. A user wishes to bring some files into the SRCP
2. The user connects to their “upload” triage folder using SFTP and uploads the file
3. They notify a `Data Manager <https://mrc-epid-dmt.atlassian.net/servicedesk/customer/portal/6/group/30>`__ with the :ref:`info-in`
4. The Data Manager inspects the file and confirms that it meets the requirements
5. The Data Manager copies the file from the user’s “upload” triage folder to the user’s project folder and notifies the user
6. The user uses the file that is now available in their project folder

.. _SFTP-client:
Connecting to epi-analysis SRCP with SFTP
-----------------------------------------

The **address** of the epi-analysis SFTP site is ``data-epi-analysis.srcp.hpc.cam.ac.uk``.

The **username**, **password** and **2 factor authentication device** are the same as those used to log into the web interface. A connection to the Cambridge VPN is required.

SFTP Clients
~~~~~~~~~~~~

To connect, an `SFTP client <https://www.sftp.net/clients>`__ is required such as:

-  `FileZilla <https://filezilla-project.org>`__
-  `WinSCP <https://winscp.net>`__
-  `CyberDuck <https://cyberduck.io>`__
-  `rsync <https://linux.die.net/man/1/rsync>`__
-  `sftp <https://linux.die.net/man/1/sftp>`__

When setting up the Client, check that the host key matches one of these keys:

.. code-block:: console

   SHA256:j1/yov0yGMla50k3KsPiSK7fVFcjAul7goglZXG7s1o (ECDSA)
   SHA256:rLA8ooUEnrbUBL7fPolOH6D2akF9PqZXp3EtWnhGWxI (ED25519)
   SHA256:Veb3XsMSZom7dng3FHUNvbMr6wBMcfCcZ//6pTmsWgk (RSA)

If your client ever warns that the host key has changed, and it does not match one of these keys then do not proceed and contact srcpdata@mrc-epid.cam.ac.uk

Example of setting up WinSCP
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Connect to the Cambridge VPN (or use a computer that is connected to the Cambridge Network)

2. Start WinSCP where you will be presented with the Login dialogue

.. figure:: ../../images/winscp-login.png
  :scale: 50 %
  :alt: WinSCP login page

3. Choose SFTP as the protocol, enter the hostname as **data-epi-analysis.srcp.hpc.cam.ac.uk**, set the port to 22 and enter your CRSid as the username (i.e. the same username you use to log into the SRCP web interface).

.. figure:: ../../images/winscp-setup.png
  :scale: 50 %
  :alt: WinSCP login settings

4. Click Save and then click OK to save the session as a site. This will allow you to reconnected more easily in the future.

5. You will see a warning about the server key not being found in the cache. Check that the key matches one of these keys:

.. code-block:: console

   SHA256:j1/yov0yGMla50k3KsPiSK7fVFcjAul7goglZXG7s1o (ECDSA)
   SHA256:rLA8ooUEnrbUBL7fPolOH6D2akF9PqZXp3EtWnhGWxI (ED25519)
   SHA256:Veb3XsMSZom7dng3FHUNvbMr6wBMcfCcZ//6pTmsWgk (RSA)

If it is not one of these keys, then click Cancel and contact srcpdata@mrc-epid.cam.ac.uk

.. _SFTP-upload:
Example of uploading (bringing in) files using WinSCP
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Connect to the Cambridge VPN  (or use a computer that is connected to the Cambridge Network)

2. Start WinSCP where you will be presented with the Login dialogue. Select the session for the SRCP that you saved previously

.. figure:: ../../images/winscp-prev-login.png
  :scale: 50 %
  :alt: WinSCP saved login settings

3. Click the Login button.

4. Enter your CRS/Raven password (the same as for the SRCP web interface) and then enter a TOTP from your mobile device for 2 factor authentication (the same as for the SRCP web interface)

.. figure:: ../../images/winscp-totp.png
  :scale: 50 %
  :alt: WinSCP TOTP log in

5. You should now be connected. The triage upload and download folders on the SRCP are shown on the right, and your local machine’s folders on the left. You can transfer files between these locations.

.. figure:: ../../images/winscp-landing.png
  :scale: 50 %
  :alt: WinSCP landing page

6. Locate the file on your local machine (left side) that you wish to upload. Drag and drop it into the upload folder on the SRCP (right side)

.. figure:: ../../images/winscp-upload.png
  :scale: 50 %
  :alt: WinSCP file upload

7. They notify a `Data Manager <https://mrc-epid-dmt.atlassian.net/servicedesk/customer/portal/6/group/30>`__ with the :ref:`info-in`

.. _SFTP-download:
Example of downloading (taking out) files using WinSCP
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. They notify a `Data Manager <https://mrc-epid-dmt.atlassian.net/servicedesk/customer/portal/6/group/30>`__ ` with the :ref:`info-out`

2. When you have received notification from the Data Manager that the files are ready for you to download, connect to the Cambridge VPN.

3. Start WinSCP where you will be presented with the Login dialogue. Select the session for the SRCP that you saved previously

.. figure:: ../../images/winscp-prev-login.png
  :scale: 50 %
  :alt: WinSCRP saved login

4. Click the Login button.

5. Enter your CRS/Raven password (the same as for the SRCP web interface) and then enter a TOTP from your mobile device for 2 factor authentication (the same as for the SRCP web interface)

.. figure:: ../../images/winscp-totp.png
  :scale: 50 %
  :alt: WinSCRP TOTP login

6. You should now be connected. The triage upload and download folders on the SRCP are shown on the right, and your local machine’s folders on the left. You can transfer files between these locations.

.. figure:: ../../images/winscp-landing.png
  :scale: 50 %
  :alt: WinSCRP saved login

7. Locate the file on the SRCP (right side) that you wish to download. Drag and drop it to the required folder on your local machine (left side)

.. figure:: ../../images/winscp-download.png
  :scale: 50 %
  :alt: WinSCRP file download
