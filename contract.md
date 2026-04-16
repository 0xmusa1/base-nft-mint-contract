// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

// ERC721A
import "https://cdn.jsdelivr.net/npm/erc721a@4.3.0/contracts/ERC721A.sol";

// OpenZeppelin (DOĞRU VERSİYON)
import "https://cdn.jsdelivr.net/npm/@openzeppelin/contracts@4.9.5/access/Ownable.sol";
import "https://cdn.jsdelivr.net/npm/@openzeppelin/contracts@4.9.5/security/ReentrancyGuard.sol";

contract NFT is ERC721A, Ownable, ReentrancyGuard {

    uint256 public maxSupply = 1000;
    uint256 public mintPrice = 0.001 ether;

    bool public mintOpen = false;

    string private baseTokenURI;

    mapping(address => uint256) public minted;

    constructor() ERC721A("BaseNFT", "BNFT") {}

    function mint(uint256 quantity) external payable nonReentrant {
        require(mintOpen, "Closed");
        require(totalSupply() + quantity <= maxSupply, "Max");
        require(msg.value >= mintPrice * quantity, "ETH");

        _safeMint(msg.sender, quantity);
    }

    function toggleMint() external onlyOwner {
        mintOpen = !mintOpen;
    }

    function setBaseURI(string memory uri) external onlyOwner {
        baseTokenURI = uri;
    }

    function withdraw() external onlyOwner {
        payable(owner()).transfer(address(this).balance);
    }

    function _baseURI() internal view override returns (string memory) {
        return baseTokenURI;
    }
}
