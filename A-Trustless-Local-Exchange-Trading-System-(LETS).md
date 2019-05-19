LETS is aimed at developing a local economy and is usually used by people of a locality in the vicinity of each other. A committee managed LETS is described at [this link](https://github.com/ergoplatform/ergo/wiki/A-Local-Exchange-Trading-System-On-Top-Of-Ergo). We call such a system a _managed_ or _permissioned_, since it depends on a trusted committee. Here we describe a **trustless** LETS system, i.e., one where there is no management committee. 

LETS involves several parties that agree to use some form of "local currency", usually pegged to the country's main currency at a 1:1 rate. Assume that our LETS is based in a fictitious country whose currency is called a **Greckle**, and the exchange is done in "local Greckles", which are considered to be equivalent to national Greckles.

Each user in LETS has an _account_, which contains the Greckle balance of that user. On joining, each user has a balance of zero. The balance is stored in a (possibly decentralized) ledger. An interesting feature of LETS is that a user with zero balance can also "withdraw" money, but only for paying another LETS user. 

As an example, Alice with zero balance wishes to purchase one liter of milk for 2 Greckles from Bob who is also a member of LETS with zero balance. She transfers 2 Greckles from her account to Bob's, making her balance -2 and Bob's +2. Bob can then transfer some or all of his balance to another LETS user in exchange for goods or services. 

Since we desire a trustless LETS, we cannot depend on any trusted group of people to admit users. 
 
We will assume a {\em rate oracle} identified by some global id and a singleton box containing exactly one token with this id. This box also contains the rate of Ergs to Greckles at any given period of time. The rate is updated by spending this box and creating another singleton box with the new rate.

Our LETS is represented by a global {em LETS token box} $T$ that contains, say, $l$ LETS tokens at any instance. The system could be started with $l = 10^6$. This box is protected by the script given below. The token ID uniquely defines the attributes of the LETS in use, such as the location, the currency unit, the rate oracle ID, etc, the starting number of token. 

	val tokenBox = OUTPUT(0) // first output should contain remaining LETS tokens
	def isLets(b:Box) = {
	    b.tokens(0)._1 == SELF.tokens(0)._1 && b.tokens(0)._2 == 1 && 
		blake2b256(b.propBytes) == memberBoxBytesHash &&
		SELF.R4[Long].get == 0 // start box with zero LETS balance 
	}
	val numLetsBoxes = OUTPUTS.filter({(b:Box) => isLets(b)}).size
	val validTokenBox = {
	   tokenBox.tokens(0)._1 == SELF.tokens(0)._1 && 
	   tokenBox.tokens(0)._2 == SELF.tokens(0)._2 - numLetsBoxes
	}

The value `memberBoxBytesHash` is obtained as a hash of the below script:

	val rate = DATAINPUTS(0).R4[Int]
	val validRate = DATAINPUTS(0).tokens(0)._1 == rateTokenID

	val rate = DATAINPUTS(0).R4[Int].get
	val inBalance = SELF.R4[Long].get
	val pubKey = SELF.R5[SigmaProp].get
	val index = getVar[Int](0).get
	val outBalance = OUTPUTS(index).R4[Long].get
	val letsInputs = INPUTS.filter({b:Box} => b.propBytes == SELF.propBytes)
	val letsOutputs = OUTPUTS.filter({b:Box} => b.propBytes == SELF.propBytes)

	val receiver = outBalance > inBalance && OUTPUTS(index).value == SELF.value // same ergs
	totalInBalance =  letsInputs.map({(b:Box) => b.R4[Long].get}).sum
	totalOutBalance =  letsOutputs.map({(b:Box) => b.R4[Long].get}).sum

	// negative LETS balance must be backed by ergs
	val correctErgs = outBalance > 0 || OUTPUTS(index).value == outBalance * rate 

	validRate && totalInBalance == totalOutBalance &&  
	letsInputs.size == 2 && letsOutputs.size == 2 &&
	OUTPUTS(index).propBytes == SELF.propBytes && 
	OUTPUTS(index). R5[SigmaProp].get == pubKey &&
	SELF.tokens(0)._1 == letsTokenID && OUTPUTS(index).tokens(0)._1 == letsTokenID && 
	(receiver || (pubKey && correctErgs))