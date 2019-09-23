# Breaking the Circuit Size Barrier for Secure Computation Under DDH∗ - Implementation

## Authors
**Adviser: Anat Paskin-Cherniavsky**  
* **Adi Achwal** - *Homomorphic Encryption* - [Profile](https://github.com/adiachwal122)
* **Yehuda Neumann** - *Homomorphic Encryption* - [Profile](https://github.com/Yuda4)
* **Shani Ozeri** - *Homomorphic Encryption* - [Profile](https://github.com/shani25)
* **Adiel Matuf** - *Homomorphic Encryption* - [Profile](https://github.com/matufa)  


## Introduction 
The main goal is to develop a cloud computation application that can perform calculations over encrypted ciphertext, 
while relying on homomorphic secret sharing and two non-collaborating servers.  

The power two non-collaborating servers based on FSS (function secret sharing) scheme for a function class F allows 
a client to split into succinctly described functions f0 and f1 such that for any input x we have that 
f(x) = f0(x) + f1(x), but each fi hides f. We are using branching programs which its complexity is efficient.  

The scheme described in the article provides the ability to share data without to expose it.  

An implementation of research article: [Breaking the Circuit Size Barrier for Secure Computation Under DDH∗ 
( by Elette Boyle, Niv Gilboa & Yuval Ishai)](https://eprint.iacr.org/2016/585) 

## Problem:
In a world of data privacy we want or must protect our data. On the contrary, we want to share our research or to use cloud computation, without revealing our data. Hospitals ,for example, must protect their data which influence directly over their researches. These days, Hospitals can’t use cloud computation or collaborating data with other hospitals which could impact their researches. Data privacy against quality of research (computation power or hospitals collaborating).
The main problem of hospitals is the lack of computation power individually. 
In addition, more data will gain better outcomes for future research and conclusions. 

## Main Goal:
Weak client- hospitals are weak in sense of computation power and we want to simplify the data process in order to gain fast and secure data computation. For example, tests such as MRI can be decipher using image processing more quickly and efficiently so that the doctor and the patient will be satisfied. 
In addition, the hospitals, which are the clients, will need to learn only the outputs from the servers without the need of data computations which result low expenses.
Minimum servers- in our project we implement one client, which is the hospital, and two servers, which will do the computations. In future work we would like to expand our research for multiple clients.
Efficiency for servers which are non-collaborative- hospitals do not have strong computation power. Therefore the servers, which are stronger, can do the computation using clouds such as Amazon or Google. This solution will outcome data privacy and much efficient cloud computation.
Standard Cryptographic Definitions- we rely on DDH (Decisional Diffie-Hellman) assumption which is conceptual simple.

It will be convenient to use the homomorphic secret sharing view: a client would like to secretly share an input w between 2 servers so that the servers, on input P, can locally compute additive shares of P(w).

## Previous solutions:
### Simple:
* **PIR (Private Information Retrieval)-**  
* **MPC (MultiParty Computation)-**  
### Complex:
* **FHE (Fully Homomorphic Encryption)**  
* **Multikey FHE (Full Homomorphic Encryption)-**  

## Approach:
We introduce a simple new technique for low-communication secure computation that can be based on the DDH (Decisional Diffie-Hellman) assumption and avoids the use of fully homomorphic encryption (“classical” well studied assumption).  
We construct FSS schemes for branching programs under DDH, which implies low-communication secure 2-party computation protocols under DDH.


## Client:
**Homomorphic Secret Sharing scheme-**  
**Additive secret shares-**  

## Server:
**Branching Programs-**  
* **Load an input into memory-**  
* **Add values in memory**  
* **Multiply value in memory**
* **Output value from memory**  

## Advantages:
* **Security-**  
* **Standard Cryptographic Definitions-**  
* **Branching programs-**  

## Disadvantages:
* **Function representations-**  
* **1-client 2-non-collaborating servers-**  
* **Works efficiently only in Branching Program size**  

## References:
* [E. Boyle, N. Gilboa and Y. Ishai. Breaking the Circuit Size Barrier for Secure Computation Under DDH.](https://eprint.iacr.org/2016/585)
* [B. Chor and N. Gilboa. Computationally Private Information Retrieval (Extended Abstract) (1997).](https://dl.acm.org/citation.cfm?id=258609)
* [A. L´opez-Alt, E. Tromer and V. Vaikuntanathan. On-the-Fly Multiparty Computation on the Cloud via Multikey Fully Homomorphic Encryption.](https://eprint.iacr.org/2013/094.pdf)
* [M. van Dijk, C. Gentry, S. Halevi, and V. Vaikuntanathan. Fully homomorphic encryption
over the integers.](https://eprint.iacr.org/2009/616.pdf) 
* [R. Player. Parameter Selection in Ring-LWE-based Fully Homomorphic Encryption.](http://malb.io/discrete-subgroup/slides/2017-09-29-player.pdf)

