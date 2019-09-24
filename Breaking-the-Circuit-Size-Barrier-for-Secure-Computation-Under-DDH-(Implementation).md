# Authors
**Adviser: Anat Paskin-Cherniavsky**  
* **Adi Achwal** - *Homomorphic Encryption* - [Profile](https://github.com/adiachwal122)
* **Yehuda Neumann** - *Homomorphic Encryption* - [Profile](https://github.com/Yuda4)
* **Shani Ozeri** - *Homomorphic Encryption* - [Profile](https://github.com/shani25)
* **Adiel Matuf** - *Homomorphic Encryption* - [Profile](https://github.com/matufa)  


# Introduction 
The main goal is to develop a cloud computation application that can perform calculations over encrypted ciphertext, 
while relying on homomorphic secret sharing and two non-collaborating servers.  

The power two non-collaborating servers based on FSS (function secret sharing) scheme for a function class F allows 
a client to split into succinctly described functions f0 and f1 such that for any input x we have that 
f(x) = f0(x) + f1(x), but each fi hides f. We are using branching programs which its complexity is efficient.  

The scheme described in the article provides the ability to share data without to expose it.  

An implementation of research article: [Breaking the Circuit Size Barrier for Secure Computation Under DDH∗ 
( by Elette Boyle, Niv Gilboa & Yuval Ishai)](https://eprint.iacr.org/2016/585) 

# Problem:
In a world of data privacy we want or must protect our data. On the contrary, we want to share our research or to use cloud computation, without revealing our data. Hospitals ,for example, must protect their data which influence directly over their researches. These days, Hospitals can’t use cloud computation or collaborating data with other hospitals which could impact their researches. Data privacy against quality of research (computation power or hospitals collaborating).
The main problem of hospitals is the lack of computation power individually. 
In addition, more data will gain better outcomes for future research and conclusions. 

# Main Goal:  
* Weak client- hospitals are weak in sense of computation power and we want to simplify the data process in order to gain fast and secure data computation. For example, tests such as MRI can be decipher using image processing more quickly and efficiently so that the doctor and the patient will be satisfied.
In addition, the hospitals, which are the clients, will need to learn only the outputs from the servers without the need of data computations which result low expenses.
* Minimum servers- in our project we implement one client, which is the hospital, and two servers, which will do the computations. In future work we would like to expand our research for multiple clients.  
* Efficiency for servers which are non-collaborative- hospitals do not have strong computation power. Therefore the servers, which are stronger, can do the computation using clouds such as Amazon or Google. This solution will outcome data privacy and much efficient cloud computation.
* Standard Cryptographic Definitions- we rely on DDH (Decisional Diffie-Hellman) assumption which is conceptual simple.

It will be convenient to use the homomorphic secret sharing view: a client would like to secretly share an input w between 2 servers so that the servers, on input P, can locally compute additive shares of P(w).

# Previous solutions:
## Simple:
* **PIR (Private Information Retrieval)-** it was shown that for the bit-selection function f(x, i) = xi it is possible to break the circuit size barrier either in the multi-server model, where a client holds i and two or more servers hold x, or in the two-party model under standard cryptographic assumptions. However,  progress on extending this to other useful computations has been slow, with several partial results that do not even cover very simple types of circuits such as general DNF or CNF formulas, let alone more expressive ones such as general formulas or branching programs. The PIR is presented as information theoretic without computation assumptions.  
  
* **MPC (MultiParty Computation)-** subfield of cryptography with the goal of creating methods for parties to jointly compute a function over their inputs while keeping those inputs private. Participants (clients) want to compute the value of a public function on that private data while keeping their own inputs secret. The foundation for secure multi-party computation started in the late 1970s and was based on multiple clients and servers. This is possible due to the fact that interaction between servers is allowed. Suitable solutions are obtainable with MPC even if only one server is working properly. The servers need to communicate in order to evaluate functions which is the main disadvantage.  

## Complex:
* **FHE (Fully Homomorphic Encryption)** is a previous solution to our main problem which is to enable local computations on encrypted inputs, thus providing a general-purpose solution to the problem of low-communication secure computation. FHE is based on one server, one client.
The biggest disadvantage is that even the best known implementations of FHE are still quite slow. Moreover, while there has been significant progress on basing the feasibility of FHE on more standard or versatile assumptions, the set of cryptographic assumptions on which FHE can be based is still very narrow, and in particular it does not include any of the “traditional” assumptions that were known in the 20th century (mostly LWE-based - more modern, less standard).
The current homomorphic encryption schemes suffer from three limitations when it comes to impact to enterprise application to database workflows:
FHE schemes are extremely slow and require large memory compared to plaintext operations making them impractical for most database queries.  

* **Multikey FHE (Full Homomorphic Encryption)-** capable of operating on inputs encrypted under multiple, unrelated keys. A ciphertext resulting from a multikey evaluation can be jointly decrypted using the secret keys of all the users involved in the computation. 
The users (clients), who have uploaded their large data stores to the cloud in encrypted form, then decide to compute some joint function of their data. For example, they may wish the cloud to compute joint statistical information on their databases (without leaking anything but the final decision). This scenario is significantly more complex. First, the participants involved in the computation and the function to be computed may be dynamically chosen, well after the data has been encrypted and uploaded to the cloud. Secondly, once the function is chosen, we should not expect the users to be online all the time, and consequently it is imperative that the cloud be able to perform the bulk of this computation non-interactively, without consulting the participants at all. Finally, all the burden of computation should indeed be carried by the cloud: the computational and communication complexity of the users should depend only on the size of the individual inputs and the output, and should be independent of both the complexity of the function computed and the total number of users in the system, both of which could be very large.  

# Approach:
We introduce a simple new technique for low-communication secure computation that can be based on the DDH (Decisional Diffie-Hellman) assumption and avoids the use of fully homomorphic encryption (“classical” well studied assumption).  
We construct FSS schemes for branching programs under DDH, which implies low-communication secure 2-party computation protocols under DDH.


## Client:
**Homomorphic Secret Sharing scheme-** The HSS idea is inspired by a (2-party) FSS (Function Secret Sharing) scheme for a function class F allows a client to split (a representation of) f ∈ F into succinctly described functions f0 and f1 such that for any input x we have that f(x) = f0(x) + f1(x) (over some Abelian group), but each fb hides f. 
The idea is that by encrypting the inputs and applying FSS to the function f 0 that first decrypts the inputs and then computes f, the parties can shift the bulk of the work required for securely evaluating f to local evaluations of f_0 and f_1 .
For the purpose of presenting our results, it is more convenient to consider a dual version of FSS that can also be viewed as a form of “homomorphic secret sharing” or alternatively a variant of threshold FHE.  

**Additive secret shares-** each value y in memory of the RMS program will be maintained via two sets of Zq additive secret shares: (y) itself, and (cy)—namely, a secret sharing of the product of y with the ElGamal secret key c of the system. We start with secret shares of this form for each input value. Then, after each emulated RMS instruction, we will maintain the invariant that each newly computed memory value is also stored as secret shares in this fashion.

**ElGamal encryption-** we use ElGamal which is based on DDH assumption for the share algorithm in the server.

## Server:
The class of RMS (Restricted Multiplication Straight-line) programs consists of a magnitude bound 1M and an arbitrary sequence of the four following instructions:

* **Load an input into memory-** client shares input via HSS.
All this complicated HSS structure was to aid subsequent computations.  

* **Add values in memory-** The trick for competition linear functions is possible due to additive secret shares which is part of the client’s HSS structure. A combination of a natural threshold version of ElGamal and linear secret sharing allows the servers to locally multiply an encrypted input w (local linear combination of the shares) with an additively secret-shared value x (we use intermediate values which are the results of previous local computations), such that the result z = wx is shared between the servers.  

* **Multiply value in memory-**  
**Note this only works if at least one variable is an input variable.**  
“Multiplicative” secret shares: appears only as intermediate values during the execution of homomorphic evaluation (of multiplication), and are then converted back to additive shares via DistributedDLog (which is possible due to DDH assumptions).  
**Note that our use of Branching Programs-** “multiplicative” shares ((z)) refers here to a sharing of g^z as opposed to z itself. 
---- **DistributedDLog- The coolest:**
Converting multiplicative shares to additive shares seems impossible without the help of the client, due to the intractability of computing discrete logarithms in G. The most surprising idea is that if we allow for an inverse polynomial error probability, and assuming there are only 2 servers, the servers can convert multiplicative shares of g^z into linear shares of z without any interaction.  
This algorithm intuitively converts a multiplicative secret sharing of g^x to an additive secret sharing of the value x, with inverse polynomial probability of error.
DistributedDLog receives as input a group element h ∈ G and outputs an integer i and outputs the distance on the cycle generated by g ∈ G between h and the first h 0 ∈ G such that a PRF (Pseudo-Random Function) outputs 0 on z. Once the PRF is fixed, DistributedDLog is a deterministic procedure and consequently two invocations of the procedure with the same element h result in the same output i. Two invocations of the procedure on inputs h and h · g x for a small x result, with good probability (over the initial choice of PRF seed), in outputs i and i − x for some i ∈ Z. Therefore, the DistributedDLog procedure converts a difference of small x in the cycle generated by g in G to the same difference over Z.

* **Output value from memory**, as element of Z_β- Send back output variables to the client.  

# Advantages:
* **Security-**  The corresponding security notion guarantees computational secrecy of an encrypted input given the public key, the ciphertext, and evaluation key of any single server. In a setting consisting of two servers and an arbitrary number of clients, the above security notion implies that inputs contributed by a set of uncorrupted clients remain secure even if one of the two servers colludes with all the remaining clients.  

* **Standard Cryptographic Definitions-**  
**ElGamal encryption-** 
The ElGamal encryption scheme, whose security is based on the DDH assumption. 
We will omit the group G and the generator g when they are clear from the context.
Our construction requires a circular security assumption on the underlying bit encryption scheme, in which an efficient adversary cannot distinguish between encryptions of the bits of the secret key from encryptions of 0. We present a simplified (weaker) version of the more general notion of key-dependent security as introduced by Black et al.  
**Pseudorandom functions-** We will rely on pseudorandom functions mapping (representations of) DDH group elements to bit-strings. We write φ ← PRFGen(1^λ) to denote the choice of a key defining a PRF φ whose (polynomial-length) domain and range will be specified.  

* **Branching programs-** Suitable for many useful computations such as calculating statistics for hospitals.  

# Disadvantages:
* **Function representations-** our constructions natively support programs that perform arithmetic computations over (small) integers.  

* **1-client 2-non-collaborating servers-** we rely on the assumption which the 2 servers do not communicate.  

* **There have m-client 2 servers.** (future work) (security disadvantage over 1 server - FHE)  

* **Works efficiently only in Branching Program size** (disadvantage over circuit size in FHE, lots of libraries implementing FHE).  

# References:
* [E. Boyle, N. Gilboa and Y. Ishai. Breaking the Circuit Size Barrier for Secure Computation Under DDH.](https://eprint.iacr.org/2016/585)
* [B. Chor and N. Gilboa. Computationally Private Information Retrieval (Extended Abstract) (1997).](https://dl.acm.org/citation.cfm?id=258609)
* [A. L´opez-Alt, E. Tromer and V. Vaikuntanathan. On-the-Fly Multiparty Computation on the Cloud via Multikey Fully Homomorphic Encryption.](https://eprint.iacr.org/2013/094.pdf)
* [M. van Dijk, C. Gentry, S. Halevi, and V. Vaikuntanathan. Fully homomorphic encryption
over the integers.](https://eprint.iacr.org/2009/616.pdf) 
* [R. Player. Parameter Selection in Ring-LWE-based Fully Homomorphic Encryption.](http://malb.io/discrete-subgroup/slides/2017-09-29-player.pdf)

