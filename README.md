# URI-Storage-for-NFT
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleNFTMetadata {
    mapping(uint256 => string) public tokenURIs;
    uint256 public tokenCounter;

    function mintWithURI(address to, string memory uri) public {
        tokenCounter++;
        tokenURIs[tokenCounter] = uri;
        // In real NFT, you would call _safeMint here if using ERC721
    }

    function getTokenURI(uint256 tokenId) public view returns (string memory) {
        return tokenURIs[tokenId];
    }
}
