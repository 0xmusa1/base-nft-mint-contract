// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

// ERC721A (gas optimized)
import "erc721a/contracts/ERC721A.sol";

import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

contract BaseMintNFT is ERC721A, Ownable, ReentrancyGuard {

    uint256 public maxSupply = 10000;
    uint256 public mintPrice = 0.001 ether;
    uint256 public maxPerWallet = 5;

    bool public publicMintOpen = false;

    string private baseTokenURI;

    mapping(address => uint256) public minted;

    constructor(string memory _baseURI) ERC721A("BaseMintNFT", "BMN") {
        baseTokenURI = _baseURI;
    }

    // 🔥 Public Mint
    function mint(uint256 quantity) external payable nonReentrant {
        require(publicMintOpen, "Mint closed");
        require(totalSupply() + quantity <= maxSupply, "Max supply reached");
        require(minted[msg.sender] + quantity <= maxPerWallet, "Limit exceeded");
        require(msg.value >= mintPrice * quantity, "Not enough ETH");

        minted[msg.sender] += quantity;

        _safeMint(msg.sender, quantity);
    }

    // 🔒 Owner mint (airdrop vs)
    function ownerMint(address to, uint256 quantity) external onlyOwner {
        require(totalSupply() + quantity <= maxSupply, "Max supply reached");
        _safeMint(to, quantity);
    }

    // 🔧 Ayarlar
    function setMintPrice(uint256 _price) external onlyOwner {
        mintPrice = _price;
    }

    function toggleMint() external onlyOwner {
        publicMintOpen = !publicMintOpen;
    }

    function setBaseURI(string memory _uri) external onlyOwner {
        baseTokenURI = _uri;
    }

    // 💸 Withdraw
    function withdraw() external onlyOwner {
        (bool success, ) = msg.sender.call{value: address(this).balance}("");
        require(success, "Withdraw failed");
    }

    // 📦 Metadata
    function _baseURI() internal view override returns (string memory) {
        return baseTokenURI;
    }
}
