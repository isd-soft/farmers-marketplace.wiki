**Farmers Marketplace** is a web-based platform aimed at fostering connections between local farmers, artisans, and residents in Moldova. The platform provides a centralized marketplace where farmers and artisans can list their fresh produce, dairy products, crafts, and other goods, while residents can browse and purchase these items easily.  

This project addresses the growing demand for locally sourced, sustainable products by offering a convenient digital space for community-driven commerce. The system emphasizes simplicity, usability, and accessibility for all user types, ensuring that even non-technical users can participate seamlessly.  

For farmers and artisans, the platform serves as a business tool, enabling them to expand their customer base, manage inventory, and track sales. For residents, it offers a reliable source of fresh, high-quality products with the convenience of online shopping, including features like delivery or pickup options.  

The platform also supports the local economy by reducing dependency on large-scale, imported goods and empowering small-scale producers to compete effectively. Seasonal promotions, notifications for new products, and user-friendly search and filtering options enhance the overall shopping experience.  

At its core, the system is designed with scalability and flexibility in mind, making it adaptable to future expansions such as integrating more diverse product categories, payment gateways, or expanding to other regions. Built on modern web technologies, it ensures a secure and efficient user experience for both sellers and buyers.  

---

### Technical Overview:

From a technical point of view, the application represents a distributed system, based on the Client-Server pattern. The Server side will share resources and services that a large number of distributed Clients wish to access.

<div style="text-align: center;">
  <img src="https://github.com/user-attachments/assets/549fa904-c282-4ca9-9ded-c3c8ca7d5a19" alt="Client-server-model svg" width="500" />
</div>

Clients initiate interactions with the server, invoking services as needed from the server and waiting for the result of those requested.  
The communication between these 2 components is ensured by a REST API. The data is stored in a database.
