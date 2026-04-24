# MaxNumber.sol
MaxNumber.sol
pragma solidity ^0.8.20;
contract MaxNumber {
    function max(uint a, uint b) public pure returns(uint) {
        return a > b ? a : b;
    }
}
