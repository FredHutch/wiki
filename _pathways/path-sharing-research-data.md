---
title: Responsibly Sharing Research Data
main_author: sitapriyamoorthi
primary_reviewers: 
---

This pathway will guide you through the process of responsibly sharing research data with collaborators within and outside Fred Hutch. It will help you understand your data sharing obligations, identify appropriate storage and hosting platforms, and select a suitable mechanism for sharing or transferring your data.

## Pre-requisites

Before beginning this pathway, consider the following questions:

- What type of data do you intend to share, and does it contain sensitive or restricted information?
- Who do you intend to share your data with?
- Are you sharing data for an ongoing collaboration, a one-time transfer, or to support a publication or funding requirement?
- How large is your dataset, and how long does it need to remain accessible?
- Do your collaborators need read-only access or the ability to modify the data?

## Steps

### Understand Your Data Sharing Requirements

Before selecting a platform or transferring data, ensure that you are permitted to share the data with your intended recipients. Consider any applicable informed consent, IRB approvals, data use agreements, funding requirements, and institutional policies.

If your research is NIH-funded, familiarize yourself with the [NIH Data Management and Sharing Policy](/datascience/nih_data_sharing/) and review any commitments outlined in your Data Management and Sharing Plan.

If you are developing a Data Management and Sharing Plan, [DMPtool](/datademos/dmptool/) provides templates and guidance to support this process.

If you are unsure whether your data can be shared or what protections are required, contact [Data Protection](mailto:dataprotection@fredhutch.org) for guidance before proceeding.

### Determine Where to Host Your Data

The appropriate location for your data will depend on the nature of your data, its sensitivity, who needs access, and the purpose of sharing.

#### Hosting Data for Research Collaborations

Fred Hutch provides several options for hosting data that needs to be accessible to collaborators:

- [Collaboration Folders](/scicomputing/store_posix/#collaboration-folders) — Appropriate for shared access to scientific data across Fred Hutch research groups using `Fast` or `Working` storage.
- [AWS S3](/scicomputing/store_objectstore/) — Appropriate for hosting large research datasets that need to be accessible to internal or external collaborators, with appropriately configured permissions.
- [OneDrive](/scicomputing/store_collaboration/#onedrive) — Useful for sharing documents and collaborating on files.

Review the [Data Storage and Transfer Tools for Collaborating](/scicomputing/store_collaboration/) documentation to learn more about these options.

For data subject to specific regulatory or security requirements, review the [Regulated File System](/scicomputing/store_regulated/) documentation and seek guidance on appropriate storage.

#### Hosting Data for Publication or Broader Research Use

If you are sharing data to meet publication or funding requirements, or to make it available for reuse by the wider research community, consider depositing your data in an appropriate research data repository.

Review our [Data Sharing](/datascience/execute_sharing/) documentation for guidance on selecting a repository, including discipline-specific, general-purpose, and controlled-access repositories.

### Select a Mechanism for Sharing or Transferring Data

Once you have determined where your data should reside, identify how your collaborators will access or receive it.

#### Sharing Data Using Collaboration Folders

If your collaborators are within Fred Hutch and require ongoing access to shared scientific data, consider setting up a collaboration folder.

Review the documentation on [setting up collaboration folders](/scicomputing/store_posix/#collaboration-folders) and [accessing collaboration folders](/scicomputing/store_posix/#accessing-collaboration-folders).

#### Sharing or Transferring Data Using Globus

[Hutch Globus Online (HutchGO)](/scicomputing/hutchgo_overview/) is a service maintained by Scientific Computing that supports the secure transfer and sharing of research data with internal and external collaborators.

Globus is particularly useful when working with large scientific datasets or transferring data between institutions.

To get started:

- Familiarize yourself with [HutchGO and its access management concepts](/scicomputing/hutchgo_overview/).
- Work with your lab's designated data manager to [create a guest collection](/scicomputing/hutchgo_guest_collection/) for your collaborators, if needed.
- Configure access permissions appropriate to the intended recipients and permitted uses of the data.

Other transfer mechanisms, including Aspera, are described in the [Data Transfer and Storage Tools for Collaborating](/scicomputing/store_collaboration/) documentation.

### Verify and Maintain Access

Once your data has been shared:

- Confirm that your intended collaborators can access the data.
- Ensure that access is limited to authorized individuals and that permissions are appropriate.
- Provide accompanying documentation or metadata to help collaborators understand and use the data.
- Periodically review access permissions and remove access when it is no longer required.
- Ensure that the primary copy of your data remains in an appropriate storage location.

## Where to go from here

### Developing a Data Management and Sharing Plan

If you are planning a new research project or preparing a grant application, explore the following resources:

- [NIH Data Sharing Policy and Guidance](/datascience/nih_data_sharing/)
- [DMPtool](/datademos/dmptool/)

Planning for data sharing early in the research process can help ensure that the appropriate storage, permissions, documentation, and resources are in place.

### Making Your Research Data Available for Reuse

If you intend to make your research data available beyond your immediate collaborators, review the [Data Sharing Best Practices and Research Data Repositories](/datascience/execute_sharing/) documentation.

### Getting Additional Support

If you need assistance determining how to responsibly store, share, or transfer your research data:

- Request a [Data House Call](https://accelerator.fredhutch.org/dhc/) for guidance on research data management, sharing, or governance.
- Contact [Scientific Computing](mailto:scicomp@fredhutch.org) for technical assistance with storage, permissions, and data transfer.
- Contact [Data Protection](mailto:dataprotection@fredhutch.org) for questions regarding data protection and sharing restrictions.
