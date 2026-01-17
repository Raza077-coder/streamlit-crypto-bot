# streamlit-crypto-bot
"""
🚀 STREAMLIT CRYPTO BOT - 100% FREE
Complete solution with Dashboard + Telegram Bot
"""

import streamlit as st
import pandas as pd
import requests
import json
from datetime import datetime
import plotly.graph_objects as go
import plotly.express as px
import numpy as np
from PIL import Image
import io
import base64

# Page configuration
st.set_page_config(
    page_title="Free Crypto AI Bot",
    page_icon="🤖",
    layout="wide",
    initial_sidebar_state="expanded"
)

# Custom CSS for mobile optimization
st.markdown("""
<style>
    /* Mobile responsive */
    @media (max-width: 768px) {
        .stButton > button {
            width: 100%;
        }
        .css-1d391kg {
            padding: 0.5rem;
        }
    }
    
    /* Custom styling */
    .main-header {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        padding: 2rem;
        border-radius: 10px;
        color: white;
        margin-bottom: 2rem;
    }
    
    .crypto-card {
        background: white;
        padding: 1.5rem;
        border-radius: 10px;
        box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        margin: 1rem 0;
        border-left: 5px solid #667eea;
    }
    
    .stTabs [data-baseweb="tab-list"] {
        gap: 10px;
    }
    
    .stTabs [data-baseweb="tab"] {
        height: 50px;
        white-space: pre-wrap;
        background-color: #f0f2f6;
        border-radius: 5px 5px 0px 0px;
        gap: 1px;
        padding: 10px 16px;
    }
</style>
""", unsafe_allow_html=True)

# Initialize session state for memory
if 'conversation_history' not in st.session_state:
    st.session_state.conversation_history = []
if 'favorite_coins' not in st.session_state:
    st.session_state.favorite_coins = ['bitcoin', 'ethereum', 'solana']
if 'user_data' not in st.session_state:
    st.session_state.user_data = {}

# FREE Crypto APIs (No keys needed)
CRYPTO_APIS = {
    "coin_gecko": "https://api.coingecko.com/api/v3",
    "coin_cap": "https://api.coincap.io/v2",
    "binance": "https://api.binance.com/api/v3"
}

class CryptoBotAI:
    def __init__(self):
        self.history = []
        
    def get_coin_price(self, coin_id="bitcoin"):
        """Get cryptocurrency price - FREE API"""
        try:
            url = f"{CRYPTO_APIS['coin_gecko']}/simple/price"
            params = {
                "ids": coin_id,
                "vs_currencies": "usd,inr,eur",
                "include_market_cap": "true",
                "include_24hr_change": "true",
                "include_last_updated_at": "true"
            }
            
            response = requests.get(url, params=params, timeout=10)
            if response.status_code == 200:
                return response.json()
        except:
            # Fallback to alternative API
            try:
                url = f"{CRYPTO_APIS['coin_cap']}/assets/{coin_id}"
                response = requests.get(url)
                if response.status_code == 200:
                    data = response.json()["data"]
                    return {
                        coin_id: {
                            "usd": float(data["priceUsd"]),
                            "usd_market_cap": float(data["marketCapUsd"]),
                            "usd_24h_change": float(data["changePercent24Hr"])
                        }
                    }
            except:
                pass
        return None
    
    def search_coins(self, query):
        """Search for cryptocurrency"""
        try:
            url = f"{CRYPTO_APIS['coin_gecko']}/search"
            params = {"query": query}
            response = requests.get(url, params=params)
            if response.status_code == 200:
                return response.json().get("coins", [])[:10]
        except:
            pass
        return []
    
    def get_top_cryptos(self, limit=20):
        """Get top cryptocurrencies"""
        try:
            url = f"{CRYPTO_APIS['coin_gecko']}/coins/markets"
            params = {
                "vs_currency": "usd",
                "order": "market_cap_desc",
                "per_page": limit,
                "page": 1,
                "sparkline": True
            }
            
            response = requests.get(url, params=params)
            if response.status_code == 200:
                return response.json()
        except:
            pass
        return []
    
    def get_trending(self):
        """Get trending coins"""
        try:
            url = f"{CRYPTO_APIS['coin_gecko']}/search/trending"
            response = requests.get(url)
            if response.status_code == 200:
                return response.json().get("coins", [])
        except:
            pass
        return []
    
    def get_historical_data(self, coin_id="bitcoin", days=30):
        """Get historical price data"""
        try:
            url = f"{CRYPTO_APIS['coin_gecko']}/coins/{coin_id}/market_chart"
            params = {
                "vs_currency": "usd",
                "days": days,
                "interval": "daily"
            }
            
            response = requests.get(url, params=params)
            if response.status_code == 200:
                return response.json()
        except:
            pass
        return None
    
    def ai_response(self, user_input):
        """AI response generator"""
        responses = {
            "greeting": "👋 Hello! I'm your Crypto AI Assistant. How can I help you today?",
            "price": "💰 I can show you real-time cryptocurrency prices. Just select a coin from the list or search for one!",
            "trend": "📈 Check the 'Trending Coins' tab to see what's hot in the market right now!",
            "portfolio": "📊 You can track your favorite coins in the 'My Portfolio' section. Add coins to get started!",
            "help": "💡 I can help with:\n• Live crypto prices\n• Market trends\n• Portfolio tracking\n• Price alerts\n• Historical data\n\nUse the tabs above to explore!"
        }
        
        # Simple keyword matching
        user_input = user_input.lower()
        
        if any(word in user_input for word in ["hi", "hello", "hey", "namaste"]):
            return responses["greeting"]
        elif any(word in user_input for word in ["price", "rate", "cost"]):
            return responses["price"]
        elif any(word in user_input for word in ["trend", "hot", "popular"]):
            return responses["trend"]
        elif any(word in user_input for word in ["portfolio", "watchlist", "favorite"]):
            return responses["portfolio"]
        elif "help" in user_input:
            return responses["help"]
        else:
            return "🤖 I'm your Crypto AI. Try asking about:\n• Bitcoin price\n• Trending coins\n• Market analysis\nOr use the tabs above for detailed info!"

# Initialize bot
bot_ai = CryptoBotAI()

# Main App
def main():
    # Header
    col1, col2, col3 = st.columns([1, 2, 1])
    with col2:
        st.markdown("""
        <div class="main-header">
            <h1 style="text-align: center; margin: 0;">🤖 FREE Crypto AI Bot</h1>
            <p style="text-align: center; margin: 0.5rem 0 0 0;">Real-time Cryptocurrency Dashboard with AI Assistant</p>
        </div>
        """, unsafe_allow_html=True)
    
    # Sidebar
    with st.sidebar:
        st.image("https://cdn-icons-png.flaticon.com/512/1828/1828640.png", width=80)
        st.title("🤖 Crypto AI")
        
        # AI Chat Interface
        st.subheader("💬 AI Chat Assistant")
        user_input = st.text_input("Ask me anything about crypto:")
        
        if user_input:
            response = bot_ai.ai_response(user_input)
            st.session_state.conversation_history.append({
                "user": user_input,
                "bot": response,
                "time": datetime.now().strftime("%H:%M")
            })
            
            with st.expander("AI Response", expanded=True):
                st.markdown(f"**You:** {user_input}")
                st.markdown(f"**AI:** {response}")
        
        # Show conversation history
        if st.session_state.conversation_history:
            with st.expander("📝 Conversation History", expanded=False):
                for conv in st.session_state.conversation_history[-5:]:
                    st.caption(f"[{conv['time']}] You: {conv['user'][:30]}...")
                    st.caption(f"🤖: {conv['bot'][:50]}...")
        
        # Add favorite coin
        st.subheader("⭐ Favorite Coins")
        new_coin = st.text_input("Add coin (e.g., bitcoin):")
        if st.button("Add to Favorites") and new_coin:
            if new_coin not in st.session_state.favorite_coins:
                st.session_state.favorite_coins.append(new_coin.lower())
                st.success(f"Added {new_coin} to favorites!")
                st.rerun()
        
        # Display favorites
        for coin in st.session_state.favorite_coins:
            col1, col2 = st.columns([3, 1])
            with col1:
                st.write(f"• {coin.capitalize()}")
            with col2:
                if st.button("❌", key=f"remove_{coin}"):
                    st.session_state.favorite_coins.remove(coin)
                    st.rerun()
        
        # Quick actions
        st.subheader("⚡ Quick Actions")
        if st.button("🔄 Refresh All Data"):
            st.rerun()
        
        if st.button("📊 View Portfolio"):
            st.session_state.active_tab = "Portfolio"
            st.rerun()
        
        if st.button("📈 Market Overview"):
            st.session_state.active_tab = "Market"
            st.rerun()
    
    # Main content tabs
    tab1, tab2, tab3, tab4, tab5 = st.tabs([
        "📈 Market Overview", 
        "💰 Price Checker", 
        "🔥 Trending", 
        "📊 My Portfolio",
        "🤖 AI Assistant"
    ])
    
    # Tab 1: Market Overview
    with tab1:
        st.header("📈 Cryptocurrency Market Overview")
        
        # Top cryptocurrencies table
        st.subheader("Top 20 Cryptocurrencies")
        
        with st.spinner("Loading market data..."):
            top_coins = bot_ai.get_top_cryptos(20)
            
            if top_coins:
                # Create DataFrame
                df = pd.DataFrame([{
                    "Rank": coin.get("market_cap_rank", "N/A"),
                    "Coin": f"{coin.get('name', 'N/A')} ({coin.get('symbol', '').upper()})",
                    "Price (USD)": f"${coin.get('current_price', 0):,.2f}",
                    "24h Change": f"{coin.get('price_change_percentage_24h', 0):.2f}%",
                    "Market Cap": f"${coin.get('market_cap', 0):,.0f}",
                    "24h Volume": f"${coin.get('total_volume', 0):,.0f}"
                } for coin in top_coins])
                
                # Display with formatting
                st.dataframe(df, use_container_width=True, hide_index=True)
                
                # Market metrics
                col1, col2, col3, col4 = st.columns(4)
                total_market_cap = sum([coin.get("market_cap", 0) for coin in top_coins])
                total_volume = sum([coin.get("total_volume", 0) for coin in top_coins])
                
                with col1:
                    st.metric("Total Market Cap", f"${total_market_cap:,.0f}")
                with col2:
                    st.metric("24h Volume", f"${total_volume:,.0f}")
                with col3:
                    avg_change = np.mean([coin.get("price_change_percentage_24h", 0) for coin in top_coins])
                    st.metric("Avg 24h Change", f"{avg_change:.2f}%")
                with col4:
                    btc_dominance = next((coin.get("market_cap", 0) for coin in top_coins 
                                         if coin.get("symbol", "").lower() == "btc"), 0) / total_market_cap * 100
                    st.metric("BTC Dominance", f"{btc_dominance:.1f}%")
                
                # Price chart visualization
                st.subheader("Top 5 Coins - Price Chart")
                top_5 = top_coins[:5]
                
                fig = go.Figure()
                for coin in top_5:
                    fig.add_trace(go.Scatter(
                        x=[coin.get("name", "")],
                        y=[coin.get("current_price", 0)],
                        mode='markers+text',
                        name=coin.get("name", ""),
                        text=[f"${coin.get('current_price', 0):,.0f}"],
                        textposition='top center',
                        marker=dict(
                            size=coin.get("market_cap", 0) / 1e10,  # Scale by market cap
                            sizemode='area',
                            sizeref=2.*max([c.get("market_cap", 0) for c in top_5])/(40.**2),
                            sizemin=4
                        )
                    ))
                
                fig.update_layout(
                    title="Market Cap Bubble Chart",
                    xaxis_title="Cryptocurrency",
                    yaxis_title="Price (USD)",
                    showlegend=True,
                    height=400
                )
                
                st.plotly_chart(fig, use_container_width=True)
            else:
                st.error("Unable to fetch market data. Please try again.")
    
    # Tab 2: Price Checker
    with tab2:
        st.header("💰 Cryptocurrency Price Checker")
        
        col1, col2 = st.columns([2, 1])
        
        with col1:
            # Search box
            search_query = st.text_input("Search cryptocurrency:", 
                                        placeholder="e.g., bitcoin, ethereum, solana...")
            
            if search_query:
                with st.spinner(f"Searching for {search_query}..."):
                    search_results = bot_ai.search_coins(search_query)
                    
                    if search_results:
                        st.subheader("Search Results:")
                        
                        # Display results in a nice grid
                        cols = st.columns(3)
                        for idx, coin in enumerate(search_results[:9]):  # Show max 9 coins
                            with cols[idx % 3]:
                                with st.container():
                                    st.markdown(f"""
                                    <div class="crypto-card">
                                        <h4>{coin.get('name', 'N/A')}</h4>
                                        <p><strong>Symbol:</strong> {coin.get('symbol', '').upper()}</p>
                                        <p><strong>Rank:</strong> #{coin.get('market_cap_rank', 'N/A')}</p>
                                    </div>
                                    """, unsafe_allow_html=True)
                                    
                                    if st.button("View Details", key=f"view_{idx}"):
                                        st.session_state.selected_coin = coin.get('id')
                                        st.rerun()
                    else:
                        st.warning("No cryptocurrencies found. Try a different search term.")
        
        with col2:
            # Quick price check for popular coins
            st.subheader("Quick Check")
            popular_coins = ["bitcoin", "ethereum", "solana", "cardano", "polkadot"]
            
            selected_quick = st.selectbox("Select coin:", popular_coins)
            
            if st.button("Get Price", key="quick_price"):
                with st.spinner(f"Fetching {selected_quick} price..."):
                    price_data = bot_ai.get_coin_price(selected_quick)
                    
                    if price_data and selected_quick in price_data:
                        data = price_data[selected_quick]
                        
                        st.markdown(f"""
                        <div class="crypto-card">
                            <h3>{selected_quick.capitalize()}</h3>
                            <h2>${data.get('usd', 0):,.2f}</h2>
                            <p>24h Change: <span style="color: {'green' if data.get('usd_24h_change', 0) >= 0 else 'red'}">
                            {data.get('usd_24h_change', 0):.2f}%</span></p>
                            <p>Market Cap: ${data.get('usd_market_cap', 0):,.0f}</p>
                        </div>
                        """, unsafe_allow_html=True)
                        
                        # Add to favorites button
                        if selected_quick not in st.session_state.favorite_coins:
                            if st.button("⭐ Add to Favorites"):
                                st.session_state.favorite_coins.append(selected_quick)
                                st.success("Added to favorites!")
                                st.rerun()
        
        # Display selected coin details
        if 'selected_coin' in st.session_state:
            coin_id = st.session_state.selected_coin
            
            with st.spinner(f"Loading {coin_id} data..."):
                # Get price data
                price_data = bot_ai.get_coin_price(coin_id)
                
                if price_data and coin_id in price_data:
                    data = price_data[coin_id]
                    
                    # Get historical data
                    historical = bot_ai.get_historical_data(coin_id, 7)
                    
                    # Display in columns
                    col1, col2, col3 = st.columns(3)
                    
                    with col1:
                        st.metric("Current Price", f"${data.get('usd', 0):,.2f}")
                    with col2:
                        change = data.get('usd_24h_change', 0)
                        st.metric("24h Change", f"{change:.2f}%", 
                                 delta_color="normal" if change >= 0 else "inverse")
                    with col3:
                        st.metric("Market Cap", f"${data.get('usd_market_cap', 0):,.0f}")
                    
                    # Price chart if available
                    if historical and 'prices' in historical:
                        prices = historical['prices']
                        df_prices = pd.DataFrame(prices, columns=['timestamp', 'price'])
                        df_prices['date'] = pd.to_datetime(df_prices['timestamp'], unit='ms')
                        
                        fig = px.line(df_prices, x='date', y='price', 
                                     title=f"{coin_id.capitalize()} - 7 Day Price Trend")
                        fig.update_layout(height=400)
                        st.plotly_chart(fig, use_container_width=True)
                    
                    # Action buttons
                    col1, col2 = st.columns(2)
                    with col1:
                        if coin_id not in st.session_state.favorite_coins:
                            if st.button("⭐ Add to Portfolio", use_container_width=True):
                                st.session_state.favorite_coins.append(coin_id)
                                st.success(f"Added {coin_id} to portfolio!")
                                st.rerun()
                        else:
                            st.info("Already in your portfolio")
                    
                    with col2:
                        if st.button("↩️ Back to Search", use_container_width=True):
                            del st.session_state.selected_coin
                            st.rerun()
    
    # Tab 3: Trending Coins
    with tab3:
        st.header("🔥 Trending Cryptocurrencies")
        
        with st.spinner("Loading trending data..."):
            trending_coins = bot_ai.get_trending()
            
            if trending_coins:
                # Display trending coins
                st.subheader("🔥 Hot Right Now")
                
                # Convert to DataFrame for better disp
