As explained in the introduction truststocks are a finanical product realized by smart contracts on the EVM. In the following, it will be explained how these smart contracts look like and how they enforce the service to be run trustworthy and consumer orientated. 

truststocks need the following setting:
We have a service that creates value for customers. All customers pay the service by sending money to an invoice contract. This contract will automatically send a fraction of income to the truststock contract, which manages the truststocks and distributes the dividends.
The truststock contract has the following tasks:

* collect and manage deposits from investors, who think that this service will provide value service even in the future. These deposits will be called truststocks since they will be able to earn dividends. 

* allocating dividends from the income of the invoice contract to the truststock investments

* locking the truststocks until the truststock has earn a certain degree of dividends (e.g. 50% of the investment). Only if the dividends allocated to one particluar truststock is 50% of the initial investment, the initial investment plus its dividends are send back to the investor.

With this setup truststocks can unfold their power. Lets assume Bob wants to start his service. First, he builds up a service with a excellent customer experience. Then Bob wants to get the trust needed for users to use his service. Therefore he deposits some money in the truststock contract and also showcast this service to investors, who will evalute reliablilty and might bet that Bob will deliver reliable service by buying truststocks. Now all the deposits collected in the truststock contract from the investors and from Bob are locked and they only get their investments back if enough customers use their service and the truststock contract can pay enough dividends to their investment. Because only if the certain degree of dividiends is allocated to the investments, Bob and the investors are getting their money plus the dividends back.

For Bob and the investors it is very important that the service continues to have user requests since otherwise the invoice contract will not send enough money to the truststock contract and hence Bob and the investors will not be able to unlock their initial investment. By this mechanism Bob has to run a reliable service and it does not make sense to think short term and mabye accept any bribes for manipulating his service.
The beauty of this approach is that in the end, the collective of all the customers are deciding whether this service was run reliable and trustworthy. Because its open for each single customer to decide whether he still trust the service and request and pays this service. That is very powerful, decentralized, consumer oriented approach.


But this simple concept described as above as one shortfall. If all the investors and the Bob collude and simply pay many invoice in the invoice contract  by themselves they can create artifical dividends and theirby unlock their truststocks without any customers. This possibility is definitely not wanted and hence I am gonna present a more complex truststock concept.

Once again truststocks need the following setting:
We have a service that creates value for customers. All customers pay the service by sending money to an invoice contract. This contract will automatically send a fraction of income to the truststock contract, which manages the truststocks and distributes the dividends.
The truststock contract has the following components

* collect and manage deposits from investors, who think that this service will provide value service even in the future. These deposits will be called truststocks since they will be able to earn dividends. 
 **there are two kind of depoists possible: Smaller short term deposits, called shortdeposit, and larger long term deposits, called investdeposit. Shortdeposits will get less dividends than investdeposits, but their advantage is that they are getting repaid much faster.

* allocating dividends from the income of the invoice contract to the truststock investments. Shortdeposits will get only have as much dividends relative to their the money they invested as investdeposits.

* locking the truststocks until the truststocks have earned a certain percentage of dividends. (e.g. 50% of the investment). Only if the dividends allocated to one particluar truststock is 50% of the initial investment, the initial investment plus its dividends are send back to the investor.

