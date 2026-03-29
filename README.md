# SimpleCalculator2.sol
Remix - Deploy Contract On Base Network SimpleCalculator2.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleCalculator2 {
    function multiply(uint a, uint b) public pure returns (uint) {
        return a * b;
    }

    function divide(uint a, uint b) public pure returns (uint) {
        return a / b;
    }
}
