## **Creating a Front-end DApp for CryptoQuest**

Creating a front-end DApp using React to interact with all 21 smart contracts in this project is a crucial step. Here’s a step-by-step guide, updated to match the current file structure.

### **Setting Up Your Development Environment**

Ensure you have Node.js and npm installed. Then, create a new React app:

```bash
npx create-react-app cryptoquest-dapp
cd cryptoquest-dapp
```

### **Install Dependencies**

Install the necessary packages to interact with the Ethereum blockchain:

```bash
npm install ethers web3modal @web3-react/core @web3-react/injected-connector
```

### **Create a Config File for Your Contracts**

Set up a folder and file to store your contract ABIs and addresses:

```bash
mkdir src/contracts
touch src/contracts/index.js
```

In `src/contracts/index.js`:

```javascript
import CryptoQuestTheShardsOfGenesisMMPORPG from './CryptoQuestTheShardsOfGenesisMMPORPG.json';
import CryptoQuestTheShardsOfGenesisToken from './CryptoQuestTheShardsOfGenesisToken.json';
import CryptoQuestSwap from './CryptoQuestSwap.json';

// Add all 21 contracts here
import CryptoQuestShardsOfGenesisFarming from './CryptoQuestShardsOfGenesisFarming.json';
import CryptoQuestTheShardsOfGenesis1155 from './CryptoQuestTheShardsOfGenesis1155.json';
import CryptoQuestTheShardsOfGenesisBookNFT from './CryptoQuestTheShardsOfGenesisBookNFT.json';
// ... add other contracts similarly

export const CryptoQuestTheShardsOfGenesisMMPORPG_ABI = CryptoQuestTheShardsOfGenesisMMPORPG.abi;
export const CryptoQuestTheShardsOfGenesisToken_ABI = CryptoQuestTheShardsOfGenesisToken.abi;
export const CryptoQuestSwap_ABI = CryptoQuestSwap.abi;

// Add ABIs for all 21 contracts
export const CryptoQuestShardsOfGenesisFarming_ABI = CryptoQuestShardsOfGenesisFarming.abi;
export const CryptoQuestTheShardsOfGenesis1155_ABI = CryptoQuestTheShardsOfGenesis1155.abi;
export const CryptoQuestTheShardsOfGenesisBookNFT_ABI = CryptoQuestTheShardsOfGenesisBookNFT.abi;
// ... add other ABIs similarly

export const CryptoQuestTheShardsOfGenesisMMPORPG_ADDRESS = "your_contract_address_here";
export const CryptoQuestTheShardsOfGenesisToken_ADDRESS = "your_contract_address_here";
export const CryptoQuestSwap_ADDRESS = "your_contract_address_here";

// Add addresses for all 21 contracts
export const CryptoQuestShardsOfGenesisFarming_ADDRESS = "your_contract_address_here";
export const CryptoQuestTheShardsOfGenesis1155_ADDRESS = "your_contract_address_here";
export const CryptoQuestTheShardsOfGenesisBookNFT_ADDRESS = "your_contract_address_here";
// ... add other addresses similarly
```

### **Set Up Web3Modal for Wallet Connection**

Create a new file `src/utils/web3Modal.js` to manage wallet connections:

```javascript
import Web3Modal from "web3modal";
import { ethers } from "ethers";
import { InjectedConnector } from "@web3-react/injected-connector";
import { Web3Provider } from "@ethersproject/providers";

export const injected = new InjectedConnector({
    supportedChainIds: [1, 3, 4, 5, 42]
});

export const web3Modal = new Web3Modal({
    cacheProvider: true,
    providerOptions: {}
});

export const getLibrary = (provider) => {
    const library = new Web3Provider(provider);
    library.pollingInterval = 12000;
    return library;
};
```

### **Create Context for Web3**

Set up a `Web3Context` to manage web3 state across your app:

```bash
mkdir src/context
touch src/context/Web3Context.js
```

In `src/context/Web3Context.js`:

```javascript
import React, { createContext, useState, useEffect } from 'react';
import { ethers } from 'ethers';
import { web3Modal, getLibrary } from '../utils/web3Modal';

export const Web3Context = createContext();

export const Web3Provider = ({ children }) => {
    const [provider, setProvider] = useState(null);
    const [library, setLibrary] = useState(null);
    const [account, setAccount] = useState(null);
    const [chainId, setChainId] = useState(null);

    const connect = async () => {
        const instance = await web3Modal.connect();
        const library = getLibrary(instance);
        const accounts = await library.listAccounts();
        const network = await library.getNetwork();

        setProvider(instance);
        setLibrary(library);
        if (accounts) setAccount(accounts[0]);
        setChainId(network.chainId);
    };

    const disconnect = async () => {
        web3Modal.clearCachedProvider();
        setProvider(null);
        setLibrary(null);
        setAccount(null);
        setChainId(null);
    };

    useEffect(() => {
        if (web3Modal.cachedProvider) {
            connect();
        }
    }, []);

    return (
        <Web3Context.Provider value={{ connect, disconnect, provider, library, account, chainId }}>
            {children}
        </Web3Context.Provider>
    );
};
```

### **Interacting with Smart Contracts**

Set up functions to interact with your smart contracts in `src/utils/contracts.js`:

```javascript
import { ethers } from 'ethers';
import {
    CryptoQuestTheShardsOfGenesisMMPORPG_ABI,
    CryptoQuestTheShardsOfGenesisToken_ABI,
    CryptoQuestSwap_ABI,
    CryptoQuestTheShardsOfGenesisMMPORPG_ADDRESS,
    CryptoQuestTheShardsOfGenesisToken_ADDRESS,
    CryptoQuestSwap_ADDRESS,
    // Import all contract ABIs and addresses
    CryptoQuestShardsOfGenesisFarming_ABI,
    CryptoQuestShardsOfGenesisFarming_ADDRESS,
    // ... add other imports similarly
} from '../contracts';

export const getContract = (abi, address, library) => {
    const signer = library.getSigner();


    return new ethers.Contract(address, abi, signer);
};

export const getCryptoQuestTheShardsOfGenesisMMPORPGContract = (library) => {
    return getContract(CryptoQuestTheShardsOfGenesisMMPORPG_ABI, CryptoQuestTheShardsOfGenesisMMPORPG_ADDRESS, library);
};

export const getCryptoQuestTheShardsOfGenesisTokenContract = (library) => {
    return getContract(CryptoQuestTheShardsOfGenesisToken_ABI, CryptoQuestTheShardsOfGenesisToken_ADDRESS, library);
};

export const getCryptoQuestSwapContract = (library) => {
    return getContract(CryptoQuestSwap_ABI, CryptoQuestSwap_ADDRESS, library);
};

// Add functions to get other contracts similarly
export const getCryptoQuestShardsOfGenesisFarmingContract = (library) => {
    return getContract(CryptoQuestShardsOfGenesisFarming_ABI, CryptoQuestShardsOfGenesisFarming_ADDRESS, library);
};
// ... add other functions similarly
```

### **Create UI Components**

Create React components to interact with the contracts. For example, a component for the main game contract:

```bash
mkdir src/components
touch src/components/Game.js
```

In `src/components/Game.js`:

```javascript
import React, { useContext, useState } from 'react';
import { Web3Context } from '../context/Web3Context';
import { getCryptoQuestTheShardsOfGenesisMMPORPGContract } from '../utils/contracts';

const Game = () => {
    const { library, account } = useContext(Web3Context);
    const [player, setPlayer] = useState(null);

    const createPlayer = async () => {
        const contract = getCryptoQuestTheShardsOfGenesisMMPORPGContract(library);
        const tx = await contract.createPlayer();
        await tx.wait();
    };

    const fetchPlayer = async () => {
        const contract = getCryptoQuestTheShardsOfGenesisMMPORPGContract(library);
        const player = await contract.players(account);
        setPlayer(player);
    };

    return (
        <div>
            <button onClick={createPlayer}>Create Player</button>
            <button onClick={fetchPlayer}>Fetch Player</button>
            {player && (
                <div>
                    <p>Level: {player.level}</p>
                    <p>Experience: {player.experience}</p>
                </div>
            )}
        </div>
    );
};

export default Game;
```

### **Integrate Components into the App**

Add your components to `App.js`:

```javascript
import React from 'react';
import { Web3Provider } from './context/Web3Context';
import Game from './components/Game';

function App() {
    return (
        <Web3Provider>
            <div className="App">
                <h1>CryptoQuest: The Shards of Genesis</h1>
                <Game />
            </div>
        </Web3Provider>
    );
}

export default App;
```

### **Run Your DApp**

### Makefile

```makefile
# Variables
APP_NAME = cqtsog-mmorpg
NPM = npm
NODE_ENV = development
IPFS = ipfs
CURL = curl
INFURA_API = https://ipfs.infura.io:5001/api/v0

# Commands
install:
	@echo "Installing dependencies..."
	@$(NPM) install

start:
	@echo "Starting the development server..."
	@$(NPM) run dev

build:
	@echo "Building the project..."
	@$(NPM) run build

test:
	@echo "Running tests..."
	@$(NPM) test

lint:
	@echo "Linting the code..."
	@$(NPM) run lint

format:
	@echo "Formatting the code..."
	@$(NPM) run format

clean:
	@echo "Cleaning the project..."
	@rm -rf node_modules
	@rm -rf dist

setup:
	@echo "Setting up the development environment..."
	@$(NPM) install

# IPFS-related commands
ipfs-init:
	@echo "Initializing IPFS..."
	@$(IPFS) init

ipfs-start:
	@echo "Starting IPFS daemon..."
	@$(IPFS) daemon

ipfs-add:
	@echo "Adding file to IPFS..."
	@if [ -z "$(FILE)" ]; then echo "Error: FILE variable is not set"; exit 1; fi
	@$(IPFS) add $(FILE)

ipfs-pin:
	@echo "Pinning file to IPFS..."
	@if [ -z "$(CID)" ]; then echo "Error: CID variable is not set"; exit 1; fi
	@$(IPFS) pin add $(CID)

infura-add:
	@echo "Uploading file to Infura IPFS..."
	@if [ -z "$(FILE)" ]; then echo "Error: FILE variable is not set"; exit 1; fi
	@$(CURL) -X POST -F file=@$(FILE) "$(INFURA_API)/add"

infura-pin:
	@echo "Pinning file on Infura IPFS..."
	@if [ -z "$(CID)" ]; then echo "Error: CID variable is not set"; exit 1; fi
	@$(CURL) -X POST "$(INFURA_API)/pin/add?arg=$(CID)"

# Default target
.PHONY: install start build test lint format clean setup ipfs-init ipfs-start ipfs-add ipfs-pin infura-add infura-pin

# Instructions
# Use `make install` to install dependencies
# Use `make start` to start the development server
# Use `make build` to build the project
# Use `make test` to run tests
# Use `make lint` to lint the code
# Use `make format` to format the code
# Use `make clean` to clean the project
# Use `make setup` to set up the development environment
# Use `make ipfs-init` to initialize IPFS
# Use `make ipfs-start` to start the IPFS daemon
# Use `make ipfs-add FILE=<file-path>` to add a file to IPFS
# Use `make ipfs-pin CID=<cid>` to pin a file on IPFS
# Use `make infura-add FILE=<file-path>` to upload a file to Infura IPFS
# Use `make infura-pin CID=<cid>` to pin a file on Infura IPFS
```

Start your React app:

```bash
npm start
```

---

## **How to Use the Makefile**

1. **Install Dependencies**:
    ```bash
    make install
    ```

2. **Start the Development Server**:
    ```bash
    make start
    ```

3. **Build the Project**:
    ```bash
    make build
    ```

4. **Run Tests**:
    ```bash
    make test
    ```

5. **Lint the Code**:
    ```bash
    make lint
    ```

6. **Format the Code**:
    ```bash
    make format
    ```

7. **Clean the Project**:
    ```bash
    make clean
    ```

8. **Set Up the Development Environment**:
    ```bash
    make setup
    ```

9. **Initialize IPFS**:
    ```bash
    make ipfs-init
    ```

10. **Start the IPFS Daemon**:
    ```bash
    make ipfs-start
    ```

11. **Add a File to IPFS**:
    ```bash
    make ipfs-add FILE=<file-path>
    ```

12. **Pin a File on IPFS**:
    ```bash
    make ipfs-pin CID=<cid>
    ```

13. **Upload a File to Infura IPFS**:
    ```bash
    make infura-add FILE=<file-path>
    ```

14. **Pin a File on Infura IPFS**:
    ```bash
    make infura-pin CID=<cid>
    ```