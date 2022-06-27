# Project name and development team

We agreed on a temporary name: **Project Sketchbook**.
| Name | Rolle | Substitute role |
|------|-------|-----------------|
| Stefan Mente | Test manager | Technical architect |
| Daniel Nissan | Technical architect | Test manager |
| Leon Christöfl | UI-Designer | Documentation manager |
| Josef Rabmer | Teamcoordinator | Git manager |
| Miriam Brojatsch | Documentation manager | Teamcoordinator |
| Mario Kerndler | Git manager | UI-Designer |

# Initial situation

In the art world, the selling of art and the selling of an artist‘s services are essential to the upkeep of the profession as well as the industry.

There are already many websites that focus on the business of request-completion and even more websites that allow artists to take commissions from users. These requests often do not give the customer the opportunity to monitor the process of art creation and do not allow the giving of appropriate feedback. That is, if the customer is dissatisfied with the final product, the artist's and the customer's time, effort, and money may be wasted.

Furthermore, many of these websites are mainly focused on the customers and not the artists. They often do not allow enough show of an artist’s work and style, which, in turn, might make the selling of art even more difficult for artists.

# Project description

The aim of this project is to create an art-platform, which is focused on the artist and their creative process, while also integrating the customer in said process, to ensure a satisfiable end result for all parties involved.

For this purpose a new web application will be created. The application should cover most of the important features of already existing platforms while also adding more customer-artist interaction and feedback. Naturally, artists and customers will be part of the target groups, see section [Target groups](#target-groups) for more.

In this project we will focus on digital art. This is because digital art is easier to display in a digital context and it will be easier for the artist to share their sketches and drawings. The platform can be used for physical art in just the same way but the experience for artists and customers alike may differ.

The platform will allow customers to browse artworks, search for and chat with artists as well as issue commissions. Artists use the platform to showcase their art and provide their services. Some initial requirements can be found under [Feature List](#feature-list)

When first navigating onto the site, visitors can view artworks in a feed. They can also navigate to the commissions board, where existing commission requests are displayed, and to the profile of customers and artists to view them.

Customers and artists first need to create an account to use additional role-specific features.

Customers can issue commissions either directly or via the commission board. They can chat with artists and provide feedback regarding their ongoing commissions. They can view their own commissions and review artists. When creating an account, customers can provide detailed information that might be necessary for future orders.

Artists display their work on their profile. They can upload their past work or display completed commissions. They can either accept direct commissions or accept commissions that have been posted on the board. During the creation process, they need to provide the customer with updates on their work (in the form of sketches, progress pictures, etc.). After receiving feedback from the customer, they can make adjustments based on this input and continue working. After completing the commission, the artist can then deliver the art work and review the customer based on their interaction.

# Target groups

**Artists** use the system primarily to accept offered commissions for payment and, if necessary, to implement them. Furthermore, images and artworks can be uploaded and edited for display/administration. The artists can choose from a variety of commissions and accept them. Payment occurs upfront. Artists and customers are in contact after agreement, with the help of a chat and order feedback. After completion of the order, it is possible for the customer to review the artist.

**Customers** can create their commissions on the platform and manage them. Furthermore, artworks that have been uploaded and displayed by the various artists can be viewed. If an artist has accepted a commission posted to the commission board, it is possible to communicate with the artist via chat or commission feedback. Commissions can be accepted/rejected or cancelled. An overview of all of their commissions is available to the customer, as well as the option to review the artist who has worked on one of those commissions.

# Feature list

| Id | Feature | Description | Customerpriority | Effort |
|----|---------|-------------|------------------|--------|
| 1 | Creating an account for user | A customer can register with username, name, surname, email and password. Confirmation via email, password saved as Hash. | M | 4 |
| 2 | Upgrading an account from user to artist | The account can fulfil commissions and has access to the commissions board. | M | 4 |
| 3 | Customer can issue commissions | A customer can issue new commissions. Either directly to an artist via chat or as a post to the commission site. | H | 5 |
| 4 | Artists can browse commissions | An artist can browse the commissions and accept orders. | H | 6 |
| 5 | Customer can browse artists | A customer can browse artists. | M | 3 |
| 6 | Chat and Feedback | A customer can chat with an artist and can give feedback during creation of their commission. | M | 3 |
| 7 | Customer can pay on-site | A customer can pay on-site and receives a receipt. | H | 8 |
| 8 | Search | A customer can search for artists and artworks. | M | 7 |
| 9 | Artists can reject/accept commissions | An artist can reject or accept a commission issued by a customer. | H | 5 |
| 10 | Customer can reject/accept artists | A customer can reject or accept an artist for an issued commission. | H | 5 |
| 11 | Artists can upload their work | An artist can upload their artwork and pictures of the creation process. | H | 6 |
| 12 | Artists can delete their work | An artist can delete their artwork and pictures of the creation process. | M | 4 |
| 13 | Artists can upload/edit a description | An artist can upload a description and individualize their account. | H | 8 |
| 14 | Customer reviewing| A customer can review their commissions. | M | 5 |
| 15 | Artists can edit their gallery | An artist can individualize their gallery. | M | 6 |

![artdom_2_remake_1 drawio](https://user-images.githubusercontent.com/28046379/176009339-94c3b98f-f7de-4039-b627-e38ac25b17be.png)
