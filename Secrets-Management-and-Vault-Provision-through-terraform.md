




what is secret ? Why it's important?

Every application have lots of credentials such as passwords, cryptographic signatures, hashes and internal domains. Developers try to reduce the risk of expose these secrets. Sometime developers will succeed , sometime these developers leave a foot print that mark will used to take control over application, in some cases. While in few cases developers and companies will paid a huge price of minor mistake. Just imagine will a group of hackers will succeed in taking control over application or part of application with anyone negligence . Actually behind scene hacker try to manipulate the logical architecture of a mind (code). When you hear about a multi-billion company compromise or Sybill attack in Facebook 2016 , dirty-cow Google. These and many more accidents defined how much your data valuable. In other words data is oil fields in information age.

Why secret management ? A process to keep, transmit, retrieve the credentials in a secure mechanism. Vault is one of the mechanism that introduce by hashicop. Vault build upon raft protocol (consensus algorithm).

Why does provision means ? to automate something & some resources. Since vault is an secret management software and you're interested in vault provision. Automate secrets resource man is our priority. Little confusing. Just imagine you will create application where whole application resources are manage automatically. However credentials either in dynamic cryptography state ( data will change with map function value more than once), dynamic signature state ( digital signature computation on data ) and dynamic secret state ( secrets generation on data) and static cryptography (data will change with map function one time or unique signature of a data which will be remain same whenever same data will pass through).

I will describe my whole idea in a blog, if you're curious then watch the code-base which will available on git-hub.

https://github.com/WisdomEnigma/Epislon_secrets

Why vault plugin for your application? If your application deploy on cloud or public cloud such as aws, azure and gcp, hashicop cloud etc. then your application required this plugin. It will automate secrets management resources such as keys storage, retrieve etc. Have a good day