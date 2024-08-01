## Implemented PCI DSS Regulations:

### Firewall Configuration (Requirement 1)

For Requirement 1 of PCI DSS compliance, we implemented a firewall configuration in our Azure SQL database. This configuration restricts access only to authorized users, ensuring that sensitive data, including cardholder information, is protected from unauthorized access.

By enabling the firewall, we establish a secure barrier around our database, preventing external entities from accessing it without proper authentication. This measure enhances the overall security posture of our application and helps mitigate the risk of data breaches and unauthorized access.

With the firewall configuration in place, we can confidently safeguard the integrity and confidentiality of cardholder data stored in our database, thereby fulfilling the requirements of Requirement 1 of the PCI DSS standards.

### Secure Transmission (Requirement 3)

For Requirement 3 of PCI DSS compliance, we hosted our application on Azure App Service, which adheres to PCI Standards 3.0 and 3.1. Azure App Service offers a secure hosting environment that ensures data transmission between the frontend and backend components is encrypted and compliant with PCI standards.

By leveraging Azure App Service, we benefit from robust security features and protocols that safeguard the confidentiality and integrity of data transmitted over the network. Azure App Service utilizes industry-standard encryption mechanisms and adheres to strict security standards, providing assurance that sensitive information, such as cardholder data, is protected during transmission.

With Azure App Service as our hosting platform, we can confidently meet the requirements of Requirement 3 of the PCI DSS standards, thereby ensuring secure transmission of data and maintaining compliance with PCI regulations.

### Credit Card Data Encryption (Requirement 4)

Implemented RSA encryption algorithm [6] using the node-forge library for the ciphering process [4]. This library provides a secure method for encrypting credit card data. The encryption process utilizes a public key provided by Azure Key Vault, which establishes the encryption protocol of the application. The ciphering process is performed in the frontend component of the application written in React.

Utilized logic apps in the backend component, leveraging Azure Key Vault resources to decipher the cipher-text containing credit card information. It's important to highlight that the credit card information is only used to process payments with Paysafe, our credit card processor provider [2]. We do not store the credit card information anywhere in the application; it is encrypted solely to secure the transmission between the frontend and the backend.

### Restrict Physical Access to Cardholder Data (Requirement 9)

To comply with Requirement 9 of PCI DSS, which mandates restricting physical access to cardholder data, we have chosen to deploy our application in Microsoft Azure Cloud.

Microsoft Azure Data Centers adhere to stringent physical security regulations to ensure the protection of sensitive data. These measures include 24/7 monitoring, access controls, surveillance systems, and biometric authentication, among others.

By leveraging Microsoft Azure Cloud, we benefit from a secure infrastructure that meets the physical security requirements outlined in Requirement 9 of PCI DSS. Microsoft's commitment to physical security ensures the protection of cardholder data and enhances the overall security posture of our application.

For more information on Microsoft Azure's physical security measures, please visit: Microsoft Azure Physical Security

### Decision Not to Store Card Data

Following the recommendation of the PCI Security Standards Council, LLC., which advises that the best way to protect against data breaches is to avoid storing card data altogether, we have decided not to store credit card information within our system. Instead, we are implementing a strategy where only authorization tokens of the transactions are stored. 

### Paysafe Integration, Payment Processor Integration, and Demo Account Usage

As part of our effort to securely handle credit card transactions and adhere to PCI DSS compliance requirements, we have integrated Paysafe's API into our pet adoption platform.

Paysafe offers a comprehensive set of tools and services for payment processing, ensuring the security and reliability of our payment transactions. By leveraging Paysafe's API, we can securely collect and process payment information while maintaining compliance with PCI DSS regulations.

To streamline the development and testing process, we have opted to use Paysafe's demo account for API integration. This allows us to implement and test the payment functionality within our platform without processing real financial transactions.

Using Paysafe's demo account enables us to validate the integration of payment features, test various scenarios, and ensure seamless functionality before deploying the solution to production. 