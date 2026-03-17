# 🐾 Pokemon Cards - GraphQL & React

A modern, responsive web application that displays Pokemon information using React and GraphQL. This project demonstrates how to integrate Apollo Client into a React application to fetch and display data from a GraphQL API.

![Pokemon Cards Mockup](https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/25.png)

## 🚀 Features

- **GraphQL Integration**: Fetches real-time Pokemon data using Apollo Client.
- **Dynamic Display**: Shows Pokemon names, images, Max HP, and Max CP.
- **Special Attacks**: Lists individual special attacks for each Pokemon.
- **Responsive Design**: Clean and interactive layout for viewing multiple Pokemon cards.

## 🛠️ Tech Stack

- **Frontend**: [React.js](https://reactjs.org/) (Hooks, Functional Components)
- **Data Fetching**: [Apollo Client](https://www.apollographql.com/docs/react/)
- **API**: GraphQL Pokemon API (`https://graphql-pokemon2.vercel.app/`)
- **Styling**: CSS with BEM methodology (App.css)

## 📦 Getting Started

### Prerequisites

- Node.js (v14 or later)
- npm or yarn

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd pokemon-cards
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm start
   ```
   Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

## 📂 Project Structure

- `src/components/`: React components (`Pokemon`, `PokemonsContainer`).
- `src/graphql/`: GraphQL queries and mutations.
- `src/App.js`: Main application entry point with Apollo Provider setup.
- `src/App.css`: Styles for the cards and layout.

## 📜 GraphQL Query

The app uses the following query to fetch data:

```graphql
query pokemons($first: Int!) {
  pokemons(first: $first) {
    id
    name
    image
    maxHP
    maxCP
    attacks {
      special {
        name
        damage
      }
    }
  }
}
```

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
