# quickwater3.netlify.app
This is my project on Quick water business.
Here is code of my frontend project that i have created , 

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>QUICK WATER - Liquid Trapped Edition</title>
    
    <!-- Tailwind CSS for styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Import Maps to load React and Icons directly in the browser -->
    <script type="importmap">
    {
        "imports": {
            "react": "https://esm.sh/react@18.2.0",
            "react-dom/client": "https://esm.sh/react-dom@18.2.0/client",
            "lucide-react": "https://esm.sh/lucide-react@0.292.0"
        }
    }
    </script>
    
    <!-- Babel to translate React JSX code so Chrome understands it -->
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    
    <style>
        /* Base Animations */
        @keyframes fade-in { from { opacity: 0; } to { opacity: 1; } }
        @keyframes fade-in-up { from { opacity: 0; transform: translate3d(0, 20px, 0); } to { opacity: 1; transform: translate3d(0, 0, 0); } }
        .animate-fade-in { animation: fade-in 0.6s ease-out forwards; }
        .animate-fade-in-up { animation: fade-in-up 0.6s ease-out forwards; }

        /* Liquid Sloshing Background - GPU Optimized */
        @keyframes blob {
            0% { transform: translate3d(0px, 0px, 0) scale(1) rotate(0deg); border-radius: 40% 60% 70% 30% / 40% 50% 60% 50%; }
            33% { transform: translate3d(30px, -40px, 0) scale(1.05) rotate(120deg); border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%; }
            66% { transform: translate3d(-20px, 20px, 0) scale(0.95) rotate(240deg); border-radius: 50% 50% 40% 60% / 40% 60% 50% 60%; }
            100% { transform: translate3d(0px, 0px, 0) scale(1) rotate(360deg); border-radius: 40% 60% 70% 30% / 40% 50% 60% 50%; }
        }
        .animate-blob { 
            animation: blob 15s infinite alternate ease-in-out; 
            will-change: transform, border-radius; 
        }
        .animation-delay-2000 { animation-delay: 2s; }
        .animation-delay-4000 { animation-delay: 4s; }

        /* TRAPPED AIR BUBBLES - GPU Optimized */
        @keyframes rise {
            0% { transform: translate3d(0, 100vh, 0) scale(0); opacity: 0; }
            10% { opacity: 1; transform: translate3d(0, 80vh, 0) scale(1); }
            90% { opacity: 1; }
            100% { transform: translate3d(0, -20vh, 0) scale(1.5); opacity: 0; }
        }
        .air-bubble {
            position: fixed;
            bottom: 0;
            background: radial-gradient(circle at 30% 30%, rgba(255, 255, 255, 0.9), rgba(255, 255, 255, 0.1));
            border-radius: 50%;
            box-shadow: inset 0 0 10px rgba(255, 255, 255, 0.8), 0 0 5px rgba(255,255,255,0.2);
            animation: rise linear infinite;
            pointer-events: none;
            z-index: 1;
            will-change: transform, opacity;
        }

        /* WATER DROPLET SPLASH CLICK EFFECT */
        .water-splash {
            position: fixed;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(255,255,255,0.8) 0%, rgba(255,255,255,0) 60%);
            border: 2px solid rgba(255, 255, 255, 0.8);
            transform: scale(0) translateZ(0);
            animation: splash-anim 0.6s cubic-bezier(0.1, 0.8, 0.3, 1) forwards;
            pointer-events: none;
            z-index: 9999;
            box-shadow: inset 0 0 15px rgba(0, 167, 157, 0.4), 0 0 10px rgba(255,255,255,0.6);
            will-change: transform, opacity;
        }
        @keyframes splash-anim {
            0% { transform: scale(0) translateZ(0); opacity: 1; border-width: 4px; }
            40% { background: transparent; border-width: 2px; }
            100% { transform: scale(4) translateZ(0); opacity: 0; border-width: 0px; }
        }

        /* LIQUID GLASS CAPSULE CONTAINERS */
        .glass-capsule {
            background: linear-gradient(135deg, rgba(255,255,255,0.12) 0%, rgba(255,255,255,0.02) 100%);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255,255,255,0.2);
            box-shadow: 
                0 10px 25px rgba(0, 0, 0, 0.15),
                inset 0 1px 0 rgba(255, 255, 255, 0.4),
                inset 0 -1px 0 rgba(0, 0, 0, 0.1),
                inset 0 10px 20px -10px rgba(255, 255, 255, 0.1);
            border-radius: 2.5rem;
            transform: translateZ(0); 
        }

        /* LIQUID BUTTONS */
        .liquid-button {
            background: linear-gradient(to bottom, rgba(255,255,255,0.15), rgba(255,255,255,0.05));
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            border: 1px solid rgba(255,255,255,0.3);
            box-shadow: 
                inset 0 2px 4px rgba(255,255,255,0.4), 
                inset 0 -2px 4px rgba(0,0,0,0.2), 
                0 4px 10px rgba(0,0,0,0.2);
            transition: transform 0.2s, box-shadow 0.2s, background 0.2s;
            touch-action: manipulation; 
        }
        .liquid-button:active {
            transform: translateY(2px) scale(0.98);
            box-shadow: inset 0 4px 8px rgba(0,0,0,0.3);
        }
        @media (hover: hover) {
            .liquid-button:hover {
                background: linear-gradient(to bottom, rgba(255,255,255,0.25), rgba(255,255,255,0.1));
                transform: translateY(-2px);
                box-shadow: 
                    inset 0 3px 6px rgba(255,255,255,0.6), 
                    inset 0 -3px 6px rgba(0,0,0,0.2), 
                    0 8px 20px rgba(0, 167, 157, 0.4);
            }
        }

        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: rgba(15, 23, 42, 0.8); }
        ::-webkit-scrollbar-thumb { background: rgba(0,167,157,0.5); border-radius: 10px; }
    </style>
</head>
<body class="bg-slate-950 font-sans overflow-x-hidden selection:bg-[#00A79D] selection:text-white text-white">
    
    <div id="root"></div>

    <script type="text/babel" data-presets="react" data-type="module">
        import React, { useState, useEffect } from 'react';
        import { createRoot } from 'react-dom/client';
        import { 
          Menu, Search, ShoppingCart, X, Truck, Droplets, 
          Recycle, CheckCircle, ChevronRight, Info, Phone, Mail, Star, Loader2, Sparkles, QrCode
        } from 'lucide-react';

        // --- MOCK DATA ---
        const PRODUCTS = [
          { id: 1, size: '250 ml', type: 'Normal mineral water', qty: '45 pcs (1 peti)', price: 100, category: '250ml' },
          { id: 2, size: '250 ml', type: 'Customized own brand & shop', qty: '45 pcs', price: 250, category: '250ml' },
          { id: 3, size: '250 ml', type: 'Premium customized', qty: '45 pcs (1 peti)', price: 300, category: '250ml' },
          { id: 4, size: '500 ml', type: 'Normal mineral water', qty: '24 pcs (1 peti)', price: 300, category: '500ml' },
          { id: 5, size: '500 ml', type: 'Customized own brand & shop', qty: '24 pcs (1 peti)', price: 420, category: '500ml' },
          { id: 6, size: '500 ml', type: 'Premium customized', qty: '24 pcs (1 peti)', price: 550, category: '500ml' },
          { id: 7, size: '1 ltr', type: 'Normal mineral water', qty: '12 pcs (1 peti)', price: 250, category: '1ltr' },
          { id: 8, size: '1 ltr', type: 'Customized own brand & shop', qty: '12 pcs (1 peti)', price: 350, category: '1ltr' },
          { id: 9, size: '1 ltr', type: 'Premium customized', qty: '12 pcs (1 peti)', price: 480, category: '1ltr' }
        ];

        const AirBubbles = () => {
          const [bubbleCount, setBubbleCount] = useState(8);

          useEffect(() => {
            if (window.innerWidth < 768) {
              setBubbleCount(5);
            }
          }, []);

          const bubbles = Array.from({ length: bubbleCount }).map((_, i) => ({
            id: i,
            size: Math.random() * 15 + 8,
            left: Math.random() * 90 + 5,
            duration: Math.random() * 6 + 4,
            delay: Math.random() * 4
          }));

          return (
            <div className="fixed inset-0 pointer-events-none z-0 overflow-hidden">
              {bubbles.map(b => (
                <div 
                  key={b.id} 
                  className="air-bubble"
                  style={{
                    width: `${b.size}px`,
                    height: `${b.size}px`,
                    left: `${b.left}%`,
                    animationDuration: `${b.duration}s`,
                    animationDelay: `${b.delay}s`
                  }}
                />
              ))}
            </div>
          );
        };

        function App() {
          const [currentView, setCurrentView] = useState('home'); 
          const [isMenuOpen, setIsMenuOpen] = useState(false);
          const [isCartOpen, setIsCartOpen] = useState(false);
          const [isPaymentOpen, setIsPaymentOpen] = useState(false); // NEW STATE: For UPI Payment Modal
          const [cart, setCart] = useState([]);
          const [searchQuery, setSearchQuery] = useState('');
          const [orderStage, setOrderStage] = useState(0); 
          const [feedback, setFeedback] = useState('');
          const [trackingId, setTrackingId] = useState('');
          const [trackingResult, setTrackingResult] = useState(null);

          const [eventDetails, setEventDetails] = useState('');
          const [eventPlanResult, setEventPlanResult] = useState('');
          const [isPlanning, setIsPlanning] = useState(false);
          
          const [reuseIdeaResult, setReuseIdeaResult] = useState('');
          const [isFetchingReuse, setIsFetchingReuse] = useState(false);

          useEffect(() => {
            const handleGlobalClick = (e) => {
              if (['INPUT', 'TEXTAREA', 'BUTTON', 'A', 'SVG', 'PATH'].includes(e.target.tagName.toUpperCase())) return;
              
              const x = e.clientX || (e.touches && e.touches[0].clientX);
              const y = e.clientY || (e.touches && e.touches[0].clientY);
              
              if (!x || !y) return;

              const drop = document.createElement('div');
              drop.classList.add('water-splash');
              drop.style.left = `${x - 25}px`; 
              drop.style.top = `${y - 25}px`;
              drop.style.width = '50px';
              drop.style.height = '50px';
              
              document.body.appendChild(drop);
              
              setTimeout(() => {
                drop.remove();
              }, 600);
            };

            window.addEventListener('pointerdown', handleGlobalClick, { passive: true });
            return () => window.removeEventListener('pointerdown', handleGlobalClick);
          }, []);

          const apiKey = ""; 

          const callGeminiWithRetry = async (prompt, retries = 5, delay = 1000) => {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
            const payload = { contents: [{ parts: [{ text: prompt }] }] };

            for (let i = 0; i < retries; i++) {
              try {
                const response = await fetch(url, {
                  method: 'POST',
                  headers: { 'Content-Type': 'application/json' },
                  body: JSON.stringify(payload)
                });
                if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
                const data = await response.json();
                return data.candidates?.[0]?.content?.parts?.[0]?.text || "No response generated.";
              } catch (error) {
                if (i === retries - 1) throw error;
                await new Promise(res => setTimeout(res, delay));
                delay *= 2;
              }
            }
          };

          const handleGenerateEventPlan = async () => {
            if (!eventDetails.trim()) return;
            setIsPlanning(true);
            setEventPlanResult('');
            const prompt = `You are an expert event planner for 'Quick Water', a customized water bottle brand. The user is hosting the following event: "${eventDetails}". Suggest the ideal water bottle size (250ml, 500ml, or 1L), the estimated quantity needed per person, and 2 highly creative ideas for what they could print on their customized water bottle label for this specific event. Keep it concise, friendly, and use clear bullet points without complex markdown.`;
            try {
              const result = await callGeminiWithRetry(prompt);
              setEventPlanResult(result);
            } catch (error) {
              setEventPlanResult("Sorry, we couldn't generate a plan at this time. Please try again later.");
            } finally {
              setIsPlanning(false);
            }
          };

          const handleGenerateReuseIdeas = async () => {
            setIsFetchingReuse(true);
            setReuseIdeaResult('');
            const prompt = `The user just bought packaged drinking water. Give them 3 highly creative, practical, and fun ways to upcycle or reuse empty plastic water bottles. Keep it brief and use simple bullet points without complex markdown.`;
            try {
              const result = await callGeminiWithRetry(prompt);
              setReuseIdeaResult(result);
            } catch (error) {
              setReuseIdeaResult("Sorry, couldn't fetch ideas right now.");
            } finally {
              setIsFetchingReuse(false);
            }
          };

          const addToCart = (product) => {
            setCart(prev => {
              const existing = prev.find(item => item.id === product.id);
              if (existing) {
                return prev.map(item => item.id === product.id ? { ...item, count: item.count + 1 } : item);
              }
              return [...prev, { ...product, count: 1 }];
            });
          };

          const removeFromCart = (id) => {
            setCart(prev => prev.filter(item => item.id !== id));
          };

          const cartTotal = cart.reduce((sum, item) => sum + (item.price * item.count), 0);
          const cartItemCount = cart.reduce((sum, item) => sum + item.count, 0);

          const handleCheckout = () => {
            // Triggered AFTER payment is confirmed
            setIsPaymentOpen(false);
            setOrderStage(1);
            setTimeout(() => setOrderStage(2), 3000);
            setTimeout(() => setOrderStage(3), 6000);
          };

          const handleCloseModal = () => {
            setOrderStage(0);
            setCart([]); 
            setReuseIdeaResult(''); 
          };

          const handleTrackOrder = (e) => {
            e.preventDefault();
            if (trackingId.trim().length > 3) {
              setTrackingResult({
                status: 'Out for Delivery',
                date: new Date().toLocaleDateString(),
                message: 'Your order is on the way and will reach you shortly!'
              });
            } else {
              setTrackingResult({ error: 'Please enter a valid tracking ID.' });
            }
          };

          const searchTerms = searchQuery.toLowerCase().split(' ').filter(term => term.trim() !== '');
          const filteredProducts = PRODUCTS.filter(p => {
            if (searchTerms.length === 0) return true;
            return searchTerms.every(term => 
              p.type.toLowerCase().includes(term) || 
              p.size.toLowerCase().includes(term) ||
              p.category.toLowerCase().includes(term)
            );
          });

          // --- UI COMPONENTS ---

          const Navigation = () => (
            <nav className="fixed top-0 w-full glass-capsule z-50 rounded-none border-t-0 border-x-0 border-b border-white/20">
              <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div className="flex justify-between items-center h-20">
                  <div className="flex items-center gap-2 sm:gap-4">
                    <button 
                      onClick={() => setIsMenuOpen(true)}
                      className="p-2 rounded-xl hover:bg-white/10 active:bg-white/20 transition-colors text-white"
                    >
                      <Menu size={28} />
                    </button>
                    <div 
                      className="flex items-center gap-2 sm:gap-3 cursor-pointer group"
                      onClick={() => setCurrentView('home')}
                    >
                      <svg width="32" height="38" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" className="transform group-hover:scale-105 transition-transform duration-300 drop-shadow-[0_0_8px_rgba(6,182,212,0.6)]">
                        <path d="M12 2.69L15.65 7.55C18.15 10.89 19.5 14.54 18.91 17.65C18.19 21.46 15.35 23 12 23C8.65 23 5.81 21.46 5.09 17.65C4.5 14.54 5.85 10.89 8.35 7.55L12 2.69Z" fill="url(#waterGrad)" fillOpacity="0.8" stroke="white" strokeWidth="1.5"/>
                        <path d="M11 10C11.5 10 13 11 13 14" stroke="white" strokeWidth="1.5" strokeLinecap="round" opacity="0.7"/>
                        <defs>
                          <linearGradient id="waterGrad" x1="12" y1="2" x2="12" y2="23" gradientUnits="userSpaceOnUse">
                            <stop stopColor="#22D3EE" />
                            <stop offset="1" stopColor="#2563EB" />
                          </linearGradient>
                        </defs>
                      </svg>
                      <div className="flex flex-col leading-none hidden sm:flex">
                        <span className="text-xl font-black text-white tracking-tight drop-shadow-md">QUICK</span>
                        <span className="text-sm font-bold text-cyan-400 tracking-widest drop-shadow-md">WATER</span>
                      </div>
                    </div>
                  </div>

                  <div className="hidden md:flex flex-1 max-w-md mx-8 relative group">
                    <input 
                      type="text" 
                      placeholder="Search bottle sizes, types..." 
                      value={searchQuery}
                      onChange={(e) => setSearchQuery(e.target.value)}
                      className="w-full bg-white/5 border border-white/20 text-white placeholder-gray-400 rounded-full py-2 pl-12 pr-4 focus:outline-none focus:ring-2 focus:ring-cyan-400 focus:bg-white/10 transition-colors shadow-[inset_0_2px_5px_rgba(0,0,0,0.2)]"
                    />
                    <Search className="absolute left-4 top-2.5 text-white/50" size={20} />
                  </div>

                  <div className="flex items-center gap-4">
                    <button 
                      onClick={() => setIsCartOpen(true)}
                      className="relative p-2 rounded-full hover:bg-white/10 active:bg-white/20 transition-colors text-white"
                    >
                      <ShoppingCart size={26} />
                      {cartItemCount > 0 && (
                        <span className="absolute -top-1 -right-1 bg-cyan-500 text-white text-[10px] font-bold w-5 h-5 flex items-center justify-center rounded-full shadow-[0_0_8px_rgba(6,182,212,0.8)] border border-white/50">
                          {cartItemCount}
                        </span>
                      )}
                    </button>
                  </div>
                </div>
              </div>
            </nav>
          );

          const SideMenu = () => (
            <div className={`fixed inset-0 z-[60] transform transition-transform duration-300 ease-out ${isMenuOpen ? 'translate-x-0' : '-translate-x-full'}`}>
              <div className={`absolute inset-0 bg-black/50 backdrop-blur-sm transition-opacity duration-300 ${isMenuOpen ? 'opacity-100' : 'opacity-0'}`} onClick={() => setIsMenuOpen(false)} />
              <div className="absolute top-0 left-0 w-[280px] h-full glass-capsule rounded-none border-r border-white/20 shadow-2xl p-6 flex flex-col">
                <div className="flex justify-between items-center mb-8">
                  <span className="text-xl font-black text-white tracking-widest drop-shadow-md">MENU</span>
                  <button onClick={() => setIsMenuOpen(false)} className="p-2 hover:bg-white/10 active:bg-white/20 rounded-full text-white transition-colors"><X size={24}/></button>
                </div>
                <nav className="flex flex-col gap-2">
                  <button onClick={() => { setCurrentView('home'); setIsMenuOpen(false); }} className="text-left text-base font-bold text-gray-200 hover:text-cyan-300 flex items-center gap-3 p-3 hover:bg-white/10 rounded-xl transition-colors"><ChevronRight size={18}/> Home</button>
                  <button onClick={() => { setCurrentView('home'); setIsMenuOpen(false); window.scrollTo(0, 800); }} className="text-left text-base font-bold text-gray-200 hover:text-cyan-300 flex items-center gap-3 p-3 hover:bg-white/10 rounded-xl transition-colors"><ChevronRight size={18}/> Shop Bottles</button>
                  <button onClick={() => { setCurrentView('planner'); setIsMenuOpen(false); window.scrollTo(0, 0); }} className="text-left text-base font-bold text-gray-200 hover:text-cyan-300 flex items-center gap-3 p-3 hover:bg-white/10 rounded-xl transition-colors"><Sparkles size={18} className="text-cyan-400"/> AI Event Planner</button>
                  <button onClick={() => { setCurrentView('track'); setIsMenuOpen(false); }} className="text-left text-base font-bold text-gray-200 hover:text-cyan-300 flex items-center gap-3 p-3 hover:bg-white/10 rounded-xl transition-colors"><ChevronRight size={18}/> Track Order</button>
                  <button onClick={() => { setIsMenuOpen(false); window.scrollTo(0, document.body.scrollHeight); }} className="text-left text-base font-bold text-gray-200 hover:text-cyan-300 flex items-center gap-3 p-3 hover:bg-white/10 rounded-xl transition-colors"><ChevronRight size={18}/> Contact & Feedback</button>
                </nav>
                <div className="mt-auto pb-4">
                  <div className="liquid-button p-4 rounded-xl text-sm text-gray-100 font-medium">
                    <p className="flex items-center gap-3 mb-2"><Phone size={16}/> 9806790268</p>
                    <p className="flex items-center gap-3"><Mail size={16}/> quickwater@gmail.com</p>
                  </div>
                </div>
              </div>
            </div>
          );

          const CartDrawer = () => (
            <div className={`fixed inset-0 z-[60] transform transition-transform duration-300 ease-out ${isCartOpen ? 'translate-x-0' : 'translate-x-full'}`}>
              <div className={`absolute inset-0 bg-black/50 backdrop-blur-sm transition-opacity duration-300 ${isCartOpen ? 'opacity-100' : 'opacity-0'}`} onClick={() => setIsCartOpen(false)} />
              <div className="absolute top-0 right-0 w-full max-w-[320px] sm:max-w-md h-full glass-capsule rounded-none border-l border-white/20 shadow-2xl flex flex-col">
                <div className="p-5 border-b border-white/20 flex justify-between items-center bg-white/5">
                  <span className="text-xl font-black text-white flex items-center gap-2 drop-shadow-md"><ShoppingCart size={20}/> Your Cart</span>
                  <button onClick={() => setIsCartOpen(false)} className="p-2 hover:bg-white/10 active:bg-white/20 rounded-full text-white transition-colors"><X size={24}/></button>
                </div>
                
                <div className="flex-1 overflow-y-auto p-4 sm:p-6 space-y-4">
                  {cart.length === 0 ? (
                    <div className="h-full flex flex-col items-center justify-center text-gray-300 space-y-4">
                      <div className="w-20 h-20 glass-capsule rounded-full flex items-center justify-center mb-2 border border-cyan-400/50">
                        <ShoppingCart size={32} className="text-cyan-400 drop-shadow-md" />
                      </div>
                      <p className="text-base">Your cart is empty.</p>
                      <button onClick={() => setIsCartOpen(false)} className="liquid-button px-6 py-2 text-white rounded-full font-bold text-sm">Start Shopping</button>
                    </div>
                  ) : (
                    cart.map((item, idx) => (
                      <div key={idx} className="glass-capsule p-4 shadow-sm flex justify-between items-center animate-fade-in border border-white/10">
                        <div>
                          <h4 className="font-bold text-white text-sm sm:text-base">{item.size} - {item.type}</h4>
                          <p className="text-xs text-gray-300 mt-1">{item.qty}</p>
                          <p className="text-sm font-bold text-cyan-400 mt-1 drop-shadow-sm">₹{item.price} x {item.count}</p>
                        </div>
                        <div className="flex items-center gap-3">
                          <span className="font-black text-lg text-white drop-shadow-md">₹{item.price * item.count}</span>
                          <button onClick={() => removeFromCart(item.id)} className="w-8 h-8 flex items-center justify-center liquid-button hover:bg-red-500/50 rounded-full text-white"><X size={14}/></button>
                        </div>
                      </div>
                    ))
                  )}
                </div>

                {cart.length > 0 && (
                  <div className="p-5 bg-white/5 border-t border-white/20">
                    <div className="flex justify-between items-center mb-4 text-lg font-bold text-white">
                      <span>Total:</span>
                      <span className="text-cyan-400 text-2xl drop-shadow-md">₹{cartTotal}</span>
                    </div>
                    {/* CHANGED: Now opens the Payment Modal instead of checking out immediately */}
                    <button 
                      onClick={() => { setIsCartOpen(false); setIsPaymentOpen(true); }}
                      className="w-full py-3 bg-gradient-to-r from-cyan-500 to-blue-500 text-white rounded-xl font-bold hover:from-cyan-400 hover:to-blue-400 shadow-[0_4px_10px_rgba(6,182,212,0.4)] transition-colors flex items-center justify-center gap-2"
                    >
                      <CheckCircle size={18}/> Checkout securely
                    </button>
                  </div>
                )}
              </div>
            </div>
          );

          // NEW COMPONENT: UPI Payment Modal
          const PaymentModal = () => {
            if (!isPaymentOpen) return null;

            // Generate UPI Link (Using a placeholder UPI ID)
            const upiId = "quickwater@upi"; // Replace this with your real UPI ID
            const upiUrl = `upi://pay?pa=${upiId}&pn=Quick%20Water&am=${cartTotal}&cu=INR&tn=Bottle%20Order`;
            
            // Generate QR Code URL via QRServer API (Free, requires no keys)
            const qrUrl = `https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=${encodeURIComponent(upiUrl)}&color=000000&bgcolor=ffffff`;

            return (
              <div className="fixed inset-0 z-[100] flex items-center justify-center p-4">
                <div className="absolute inset-0 bg-slate-900/80 backdrop-blur-md transition-opacity duration-300" onClick={() => setIsPaymentOpen(false)} />
                
                <div className="relative w-full max-w-sm sm:max-w-md glass-capsule shadow-2xl p-6 sm:p-8 text-center transform transition-all duration-300 border border-white/20 animate-fade-in-up">
                  <div className="flex justify-between items-center mb-6 border-b border-white/10 pb-4">
                    <h2 className="text-2xl font-black text-white flex items-center gap-2 drop-shadow-md"><QrCode size={24} className="text-cyan-400"/> Pay via UPI</h2>
                    <button onClick={() => setIsPaymentOpen(false)} className="p-1 hover:bg-white/10 rounded-full text-white transition-colors"><X size={20}/></button>
                  </div>
                  
                  <p className="text-gray-300 text-sm mb-1">Amount to Pay</p>
                  <p className="text-4xl font-black text-cyan-400 mb-6 drop-shadow-md">₹{cartTotal}</p>

                  {/* QR Code for Desktop/Scanning */}
                  <div className="bg-white p-3 rounded-2xl inline-block mb-4 shadow-[0_0_20px_rgba(6,182,212,0.4)]">
                    <img src={qrUrl} alt="UPI QR Code" className="w-40 h-40 sm:w-48 sm:h-48 rounded-xl" />
                  </div>
                  <p className="text-xs sm:text-sm text-gray-400 mb-6">Scan QR code or click below to open your UPI app.</p>

                  {/* UPI Intent Button for Mobile */}
                  <a 
                    href={upiUrl}
                    className="liquid-button w-full mb-6 py-3 flex items-center justify-center gap-2 text-white font-bold rounded-xl text-sm sm:text-base"
                  >
                    Open UPI App (GPay, PhonePe, etc.)
                  </a>

                  {/* Confirm Payment Button to trigger the animations */}
                  <button 
                    onClick={() => { setIsPaymentOpen(false); handleCheckout(); }}
                    className="w-full py-3.5 bg-gradient-to-r from-green-500 to-emerald-600 hover:from-green-400 hover:to-emerald-500 text-white rounded-xl font-bold shadow-[0_4px_15px_rgba(16,185,129,0.4)] transition-all border border-white/20 text-sm sm:text-base flex items-center justify-center gap-2"
                  >
                    <CheckCircle size={18} /> I Have Paid
                  </button>
                </div>
              </div>
            );
          };

          const PostPurchaseModals = () => {
            if (orderStage === 0) return null;

            return (
              <div className="fixed inset-0 z-[100] flex items-center justify-center p-4">
                <div className="absolute inset-0 bg-slate-900/80 backdrop-blur-md transition-opacity duration-300" />
                
                <div className="relative w-full max-w-sm sm:max-w-md glass-capsule shadow-2xl p-8 text-center transform transition-all duration-300 border border-white/20">
                  
                  {orderStage === 1 && (
                    <div className="animate-fade-in-up flex flex-col items-center">
                      <div className="w-20 h-20 glass-capsule border border-green-400/80 rounded-full flex items-center justify-center mb-4 text-green-400 shadow-[0_0_20px_rgba(74,222,128,0.4)] animate-bounce">
                        <CheckCircle size={40} className="drop-shadow-[0_0_8px_rgba(74,222,128,0.8)]" />
                      </div>
                      <h2 className="text-2xl font-black text-white mb-2 drop-shadow-md">Order Placed!</h2>
                      <p className="text-gray-200 text-sm">Your payment is confirmed. A seamless liquid experience awaits.</p>
                    </div>
                  )}

                  {orderStage === 2 && (
                    <div className="animate-fade-in-up flex flex-col items-center">
                      <div className="w-20 h-20 glass-capsule border border-cyan-400/80 rounded-full flex items-center justify-center mb-4 text-cyan-400 shadow-[0_0_20px_rgba(6,182,212,0.4)] animate-pulse">
                        <Droplets size={40} className="drop-shadow-[0_0_8px_rgba(6,182,212,0.8)]" />
                      </div>
                      <h2 className="text-3xl font-black text-cyan-400 mb-2 drop-shadow-md">Every Drop Counts</h2>
                      <p className="text-gray-200 text-sm">Help us conserve our most precious resource. Don't waste water.</p>
                    </div>
                  )}

                  {orderStage === 3 && (
                    <div className="animate-fade-in-up flex flex-col items-center">
                      <div className="w-20 h-20 glass-capsule border border-emerald-400/80 rounded-full flex items-center justify-center mb-4 text-emerald-400 shadow-[0_0_20px_rgba(16,185,129,0.4)]">
                        <Recycle size={40} className="animate-[spin_4s_linear_infinite] drop-shadow-[0_0_8px_rgba(16,185,129,0.8)]" />
                      </div>
                      <h2 className="text-2xl font-black text-white mb-2 drop-shadow-md">Reuse, Don't Refuse</h2>
                      <p className="text-gray-200 mb-5 text-sm">Join our initiative for a sustainable future. Give this bottle a second life.</p>
                      
                      {!reuseIdeaResult && !isFetchingReuse && (
                        <button 
                          onClick={handleGenerateReuseIdeas}
                          className="liquid-button mb-5 px-6 py-2 text-white text-sm rounded-full font-bold flex items-center gap-2"
                        >
                          Get Creative Reuse Ideas ✨
                        </button>
                      )}

                      {isFetchingReuse && (
                        <div className="flex items-center gap-2 text-cyan-400 mb-5 glass-capsule px-4 py-2 rounded-full border-cyan-500/30 text-sm">
                          <Loader2 className="animate-spin" size={16} />
                          <span className="font-medium">Generating ideas...</span>
                        </div>
                      )}

                      {reuseIdeaResult && (
                        <div className="glass-capsule border-emerald-500/30 p-4 rounded-xl text-left text-xs text-gray-100 mb-5 w-full overflow-y-auto max-h-40 whitespace-pre-wrap shadow-[inset_0_2px_10px_rgba(0,0,0,0.3)]">
                          {reuseIdeaResult}
                        </div>
                      )}

                      <button 
                        onClick={handleCloseModal}
                        className="px-8 py-2.5 bg-gradient-to-r from-cyan-600 to-blue-600 text-white rounded-full text-sm font-bold shadow-[0_4px_10px_rgba(6,182,212,0.4)] border border-white/20"
                      >
                        Back to Shop
                      </button>
                    </div>
                  )}
                  
                </div>
              </div>
            );
          };

          const HomeView = () => (
            <div className="animate-fade-in relative z-10">
              <section className="pt-28 pb-12 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
                <div className="flex flex-col md:flex-row items-center justify-between gap-8 md:gap-12">
                  <div className="flex-1 space-y-4 md:space-y-6 text-center md:text-left mt-4 md:mt-0">
                    <div className="inline-block px-3 py-1 glass-capsule mb-1">
                       <p className="text-[10px] sm:text-xs font-bold tracking-widest text-cyan-300 uppercase drop-shadow-sm">Brand Hamara, Prachar Aapka</p>
                    </div>
                    <h1 className="text-4xl sm:text-5xl md:text-6xl lg:text-7xl font-black text-white leading-tight drop-shadow-xl">
                      Welcome to <br/>
                      <span className="text-transparent bg-clip-text bg-gradient-to-b from-cyan-300 to-blue-500 filter drop-shadow-[0_0_10px_rgba(6,182,212,0.4)]">Quick Water</span>
                    </h1>
                    <p className="text-base sm:text-lg text-gray-200 max-w-md mx-auto md:mx-0 leading-relaxed drop-shadow-md px-2 md:px-0">
                      Premium quality packaged drinking water, customized for your brand and lifestyle in a fluid experience.
                    </p>
                    <button 
                      onClick={() => window.scrollTo({ top: document.getElementById('shop-section').offsetTop - 80, behavior: 'smooth' })}
                      className="liquid-button inline-block mt-2 px-8 py-3 sm:px-10 sm:py-4 text-white rounded-full font-bold text-base sm:text-lg"
                    >
                      Customize Now
                    </button>
                  </div>
                  
                  <div className="flex-1 relative flex justify-center items-end h-[350px] sm:h-[450px] w-full max-w-sm mx-auto md:max-w-none">
                     <div className="absolute inset-0 bg-gradient-to-t from-cyan-500/20 to-transparent rounded-3xl -z-10 blur-xl"></div>
                     <img src="https://images.unsplash.com/photo-1523362628745-0c100150b504?auto=format&fit=crop&q=80&w=400&h=800" alt="Water Bottle" className="h-[320px] sm:h-[420px] object-cover rounded-[2rem] glass-capsule border-2 sm:border-4 border-white/20 animate-fade-in-up shadow-[0_10px_30px_rgba(0,0,0,0.4)]"/>
                  </div>
                </div>
              </section>

              <section id="shop-section" className="py-16 relative">
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                  <h2 className="text-3xl sm:text-4xl md:text-5xl font-black text-center text-white mb-10 sm:mb-16 tracking-tight drop-shadow-lg">
                    Choose Your Bottle
                  </h2>

                  <div className="grid grid-cols-1 lg:grid-cols-3 gap-6 sm:gap-8">
                    {/* 250ml Column */}
                    <div className="glass-capsule p-6 sm:p-8">
                      <h3 className="text-2xl sm:text-3xl font-black text-white mb-6 drop-shadow-md text-center lg:text-left">250 ml</h3>
                      <div className="space-y-4">
                        {filteredProducts.filter(p => p.category === '250ml').map(product => (
                          <div key={product.id} className="liquid-button relative p-4 sm:p-5 rounded-2xl cursor-pointer">
                            <p className="font-bold text-white text-base sm:text-lg drop-shadow-sm">{product.type}</p>
                            <p className="text-xs sm:text-sm text-gray-300 mb-2 sm:mb-3">{product.size} * {product.qty}</p>
                            <div className="flex justify-between items-end">
                              <p className="font-black text-xl sm:text-2xl text-cyan-400 drop-shadow-md">₹{product.price}</p>
                              <button onClick={() => addToCart(product)} className="px-4 py-2 bg-white/10 hover:bg-cyan-500 text-white text-sm font-bold rounded-lg transition-colors border border-white/20">Add</button>
                            </div>
                          </div>
                        ))}
                      </div>
                    </div>

                    {/* 500ml Column (Popular) */}
                    <div className="glass-capsule p-6 sm:p-8 shadow-[0_0_30px_rgba(6,182,212,0.2)] lg:-translate-y-4 border border-cyan-400/40 relative overflow-hidden">
                       <div className="absolute top-0 right-0 bg-gradient-to-r from-cyan-400 to-blue-500 text-white text-[10px] sm:text-xs font-bold px-4 py-1.5 sm:px-6 sm:py-2 rounded-bl-2xl shadow-lg border-b border-l border-white/20">Popular</div>
                      <h3 className="text-2xl sm:text-3xl font-black text-cyan-300 mb-6 drop-shadow-md text-center lg:text-left">500 ml</h3>
                      <div className="space-y-4">
                        {filteredProducts.filter(p => p.category === '500ml').map(product => (
                          <div key={product.id} className="liquid-button relative p-4 sm:p-5 rounded-2xl cursor-pointer shadow-[inset_0_2px_8px_rgba(6,182,212,0.1)] border-cyan-400/20">
                            <p className="font-bold text-white text-base sm:text-lg drop-shadow-sm">{product.type}</p>
                            <p className="text-xs sm:text-sm text-gray-200 mb-2 sm:mb-3">{product.size} * {product.qty}</p>
                            <div className="flex justify-between items-end">
                              <p className="font-black text-2xl sm:text-3xl text-cyan-400 drop-shadow-lg">₹{product.price}</p>
                              <button onClick={() => addToCart(product)} className="px-5 py-2 bg-gradient-to-r from-cyan-500 to-blue-500 text-white text-sm font-bold rounded-lg shadow-md border border-white/30">Add</button>
                            </div>
                          </div>
                        ))}
                      </div>
                    </div>

                    {/* 1 Ltr Column */}
                    <div className="glass-capsule p-6 sm:p-8">
                      <h3 className="text-2xl sm:text-3xl font-black text-white mb-6 drop-shadow-md text-center lg:text-left">1 ltr</h3>
                      <div className="space-y-4">
                        {filteredProducts.filter(p => p.category === '1ltr').map(product => (
                          <div key={product.id} className="liquid-button relative p-4 sm:p-5 rounded-2xl cursor-pointer">
                            <p className="font-bold text-white text-base sm:text-lg drop-shadow-sm">{product.type}</p>
                            <p className="text-xs sm:text-sm text-gray-300 mb-2 sm:mb-3">{product.size} * {product.qty}</p>
                            <div className="flex justify-between items-end">
                              <p className="font-black text-xl sm:text-2xl text-cyan-400 drop-shadow-md">₹{product.price}</p>
                              <button onClick={() => addToCart(product)} className="px-4 py-2 bg-white/10 hover:bg-cyan-500 text-white text-sm font-bold rounded-lg transition-colors border border-white/20">Add</button>
                            </div>
                          </div>
                        ))}
                      </div>
                    </div>
                  </div>
                  
                  {searchQuery && filteredProducts.length === 0 && (
                    <div className="text-center mt-8 text-cyan-200 text-sm sm:text-base font-bold glass-capsule p-4 sm:p-6 inline-block mx-auto border-cyan-500/30 w-full sm:w-auto">
                      No products found matching "{searchQuery}"
                    </div>
                  )}
                </div>
              </section>

              <section className="relative h-[250px] sm:h-[350px] overflow-hidden group mx-4 sm:mx-6 lg:mx-8 max-w-7xl lg:mx-auto glass-capsule p-0 my-8 sm:my-10 border border-white/20">
                <div className="absolute inset-0 bg-blue-900/30 z-10 transition-all duration-700 mix-blend-multiply"></div>
                <img 
                  src="https://images.unsplash.com/photo-1603351154351-5e2d0600bb77?auto=format&fit=crop&q=80&w=2000" 
                  alt="Water Bottles Lineup" 
                  className="w-full h-full object-cover"
                />
                <div className="absolute inset-0 z-20 flex items-center justify-center bg-gradient-to-t from-slate-900/90 via-transparent to-transparent">
                  <h2 className="text-2xl sm:text-3xl md:text-5xl font-black text-white drop-shadow-[0_4px_10px_rgba(0,0,0,0.8)] text-center px-4 mt-auto mb-8 sm:mb-16">
                    Personalized Purity
                  </h2>
                </div>
              </section>

              <section className="py-12 sm:py-20 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
                <div className="flex flex-col md:flex-row justify-between items-start gap-8 sm:gap-12 mb-10 sm:mb-16">
                  <h2 className="text-3xl sm:text-4xl md:text-5xl font-black text-white max-w-xl leading-tight drop-shadow-md text-center md:text-left w-full md:w-auto">
                    Why Choose Us?<br/>
                    <span className="text-transparent bg-clip-text bg-gradient-to-b from-cyan-300 to-blue-500">Quality & Speed</span>
                  </h2>
                  <div className="glass-capsule p-5 sm:p-6 max-w-md border-l-4 border-l-cyan-400 mx-auto md:mx-0">
                    <p className="text-base sm:text-lg text-gray-200 font-medium">
                      Quick Water is your <strong className="text-cyan-300">trusted partner</strong> for customized mineral water emphasizing <strong className="text-cyan-300">purity and safety</strong>.
                    </p>
                  </div>
                </div>

                <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6 sm:gap-8">
                  <div className="relative h-48 sm:h-64 glass-capsule p-0 overflow-hidden border border-white/20">
                    <img src="https://images.unsplash.com/photo-1527443154391-507e9dc6c5cc?auto=format&fit=crop&q=80&w=800" alt="Purity" className="w-full h-full object-cover opacity-80" />
                    <div className="absolute inset-0 bg-gradient-to-t from-slate-900 via-slate-900/40 to-transparent flex items-end p-6">
                      <span className="text-white font-bold text-xl sm:text-2xl flex items-center gap-2 drop-shadow-md"><Droplets size={24} className="text-cyan-400"/> Ultimate Purity</span>
                    </div>
                  </div>
                  <div className="relative h-48 sm:h-64 glass-capsule p-0 overflow-hidden border border-white/20">
                    <img src="https://images.unsplash.com/photo-1601584115197-04ecc0da31d7?auto=format&fit=crop&q=80&w=800" alt="Speed" className="w-full h-full object-cover opacity-80" />
                    <div className="absolute inset-0 bg-gradient-to-t from-slate-900 via-slate-900/40 to-transparent flex items-end p-6">
                      <span className="text-white font-bold text-xl sm:text-2xl flex items-center gap-2 drop-shadow-md"><Truck size={24} className="text-cyan-400"/> Rapid Delivery</span>
                    </div>
                  </div>
                  <div className="relative h-48 sm:h-64 liquid-button p-6 flex flex-col justify-center items-center text-center sm:col-span-2 md:col-span-1">
                     <div className="flex gap-1 sm:gap-2 mb-4 sm:mb-6">
                       {[...Array(5)].map((_, i) => <Star key={i} className="text-cyan-400 fill-current w-6 h-6 sm:w-8 sm:h-8 drop-shadow-[0_0_8px_rgba(6,182,212,0.6)]" />)}
                     </div>
                     <p className="text-white font-bold text-lg sm:text-xl italic drop-shadow-md">"The absolute best customized water service!"</p>
                  </div>
                </div>
              </section>
            </div>
          );

          const TrackOrderView = () => (
            <div className="min-h-[70vh] pt-28 px-4 sm:px-6 max-w-2xl mx-auto animate-fade-in flex flex-col items-center justify-center text-center relative z-10">
              <div className="w-20 h-20 sm:w-24 sm:h-24 glass-capsule rounded-full flex items-center justify-center mb-6 sm:mb-8 border border-cyan-400/40 shadow-[0_0_20px_rgba(6,182,212,0.2)]">
                <Truck size={40} className="text-cyan-400 drop-shadow-md" />
              </div>
              <h2 className="text-4xl sm:text-5xl font-black text-white mb-3 sm:mb-4 drop-shadow-md">Track Order</h2>
              <p className="text-gray-300 mb-8 sm:mb-10 text-sm sm:text-lg px-2">Enter your tracking ID below to see the current status of your shipment.</p>
              
              <form onSubmit={handleTrackOrder} className="w-full relative mb-10">
                <input 
                  type="text" 
                  value={trackingId}
                  onChange={(e) => setTrackingId(e.target.value)}
                  placeholder="e.g., QW-12345678" 
                  className="w-full glass-capsule py-4 sm:py-5 pl-6 sm:pl-8 pr-28 sm:pr-36 focus:outline-none focus:border-cyan-400 text-base sm:text-lg text-white placeholder-gray-400 shadow-[inset_0_2px_10px_rgba(0,0,0,0.3)] transition-colors"
                  required
                 
                />
                <button 
                  type="submit"
                  className="absolute right-1.5 sm:right-2 top-1.5 sm:top-2 bottom-1.5 sm:bottom-2 px-5 sm:px-8 liquid-button rounded-full font-bold text-white text-sm sm:text-base"
                >
                  Track
                </button>
              </form>

              {trackingResult && (
                <div className="w-full glass-capsule p-6 sm:p-8 animate-fade-in-up">
                  {trackingResult.error ? (
                    <p className="text-red-400 font-bold text-base sm:text-lg">{trackingResult.error}</p>
                  ) : (
                    <div>
                      <div className="inline-block px-4 py-1.5 sm:px-6 sm:py-2 glass-capsule text-green-300 rounded-full font-bold text-xs sm:text-sm mb-4 sm:mb-6 border border-green-400/40">
                        {trackingResult.status}
                      </div>
                      <h3 className="text-2xl sm:text-3xl font-bold text-white mb-2 sm:mb-3 drop-shadow-md">Arrival: Today</h3>
                      <p className="text-gray-300 text-sm sm:text-base">{trackingResult.message}</p>
                      
                      <div className="mt-8 sm:mt-10 relative pt-6 sm:pt-8">
                        <div className="absolute top-2 left-0 w-full h-2 sm:h-3 glass-capsule rounded-full p-0">
                           <div className="h-full bg-gradient-to-r from-cyan-400 to-blue-500 rounded-full w-3/4 shadow-[0_0_10px_rgba(6,182,212,0.6)]"></div>
                        </div>
                        <div className="flex justify-between text-[10px] sm:text-xs font-bold text-gray-400 mt-2 sm:mt-3">
                          <span className="text-cyan-300">Processed</span>
                          <span className="text-cyan-300 hidden sm:inline">Shipped</span>
                          <span className="text-cyan-300">Out</span>
                          <span>Delivered</span>
                        </div>
                      </div>
                    </div>
                  )}
                </div>
              )}
            </div>
          );

          const EventPlannerView = () => (
            <div className="min-h-[70vh] pt-28 px-4 sm:px-6 max-w-3xl mx-auto animate-fade-in relative z-10">
              <div className="text-center mb-8 sm:mb-12">
                <div className="w-20 h-20 sm:w-24 sm:h-24 glass-capsule rounded-full flex items-center justify-center mx-auto mb-4 sm:mb-6 border border-cyan-400/40">
                  <Sparkles size={40} className="text-cyan-400 drop-shadow-md" />
                </div>
                <h2 className="text-3xl sm:text-5xl font-black text-white mb-3 sm:mb-4 drop-shadow-md">AI Event Planner</h2>
                <p className="text-sm sm:text-base text-gray-300 max-w-xl mx-auto px-2">
                  Describe your event, and our AI will recommend the perfect bottle size, quantity, and custom label ideas.
                </p>
              </div>

              <div className="glass-capsule p-6 sm:p-10 mb-10">
                <div className="mb-6 sm:mb-8">
                  <label className="block text-white font-bold text-lg sm:text-xl mb-3 drop-shadow-sm">Event Details</label>
                  <textarea 
                    value={eventDetails}
                    onChange={(e) => setEventDetails(e.target.value)}
                    placeholder="e.g., A summer outdoor wedding with 150 guests..."
                    className="w-full glass-capsule p-4 sm:p-6 text-base sm:text-lg text-white placeholder-gray-400 focus:outline-none focus:border-cyan-400 resize-none h-32 sm:h-40 shadow-[inset_0_2px_10px_rgba(0,0,0,0.3)] transition-colors border border-white/10"
                  ></textarea>
                </div>
                
                <button 
                  onClick={handleGenerateEventPlan}
                  disabled={!eventDetails.trim() || isPlanning}
                  className="w-full sm:w-auto px-6 sm:px-10 py-4 bg-gradient-to-r from-cyan-500 to-blue-500 text-white rounded-full font-bold text-base sm:text-lg border border-white/20 shadow-[0_4px_10px_rgba(6,182,212,0.3)] disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2 sm:gap-3 mx-auto"
                >
                  {isPlanning ? (
                    <><Loader2 className="animate-spin" size={20} /> Formulating...</>
                  ) : (
                    <>Get Recommendations ✨</>
                  )}
                </button>

                {eventPlanResult && (
                  <div className="mt-8 sm:mt-12 animate-fade-in-up">
                    <h3 className="text-2xl sm:text-3xl font-black text-cyan-400 mb-4 sm:mb-6 pb-3 sm:pb-4 border-b border-white/10 drop-shadow-sm">Your Custom Plan</h3>
                    <div className="prose max-w-none text-gray-100 whitespace-pre-wrap leading-relaxed text-sm sm:text-base glass-capsule p-5 sm:p-8 shadow-[inset_0_2px_10px_rgba(0,0,0,0.2)]">
                      {eventPlanResult}
                    </div>
                  </div>
                )}
              </div>
            </div>
          );

          return (
            <div className="relative min-h-screen">
              {/* --- LIQUID SLOSHING BACKGROUND BLOBS --- */}
              <div className="fixed inset-0 z-0 pointer-events-none overflow-hidden opacity-60">
                <div className="absolute top-[-5%] left-[-10%] w-[300px] sm:w-[500px] h-[300px] sm:h-[500px] bg-cyan-600/40 filter blur-[60px] sm:blur-[80px] animate-blob"></div>
                <div className="absolute top-[30%] right-[-10%] w-[400px] sm:w-[600px] h-[400px] sm:h-[600px] bg-blue-700/30 filter blur-[80px] sm:blur-[100px] animate-blob animation-delay-2000"></div>
                <div className="absolute bottom-[-10%] left-[10%] w-[400px] sm:w-[700px] h-[400px] sm:h-[700px] bg-emerald-600/20 filter blur-[80px] sm:blur-[100px] animate-blob animation-delay-4000"></div>
              </div>

              {/* RISING TRAPPED AIR BUBBLES */}
              <AirBubbles />

              <Navigation />
              <SideMenu />
              <CartDrawer />
              <PaymentModal /> 
              <PostPurchaseModals />

              <main className="min-h-[calc(100vh-400px)] pt-4 sm:pt-8 relative z-10">
                {currentView === 'home' && <HomeView />}
                {currentView === 'track' && <TrackOrderView />}
                {currentView === 'planner' && <EventPlannerView />}
              </main>

              <footer className="glass-capsule rounded-none border-x-0 border-b-0 pt-12 sm:pt-16 pb-6 sm:pb-8 mt-8 sm:mt-12 relative overflow-hidden z-10">
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 sm:gap-12 mb-8 sm:mb-12">
                    <div className="lg:col-span-2 space-y-4 sm:space-y-6">
                      <h3 className="text-2xl sm:text-3xl font-black text-white leading-tight drop-shadow-md text-center md:text-left">
                        We prioritize accessibility and provide services for all users.
                      </h3>
                      <div className="glass-capsule p-5 inline-block mx-auto md:mx-0 flex flex-col items-center md:items-start">
                        <p className="text-xl sm:text-2xl font-black text-cyan-400 italic drop-shadow-md">"Clean India, Green India"</p>
                        <p className="text-xs sm:text-sm text-gray-300 mt-1 sm:mt-2">Supporting sustainable practices in every drop.</p>
                      </div>
                    </div>

                    <div className="space-y-4 sm:space-y-6 text-center md:text-left">
                      <div>
                        <h4 className="font-black text-white text-lg sm:text-xl mb-2 sm:mb-3">Email</h4>
                        <a href="mailto:quickwater@gmail.com" className="liquid-button text-white flex items-center justify-center md:justify-start gap-2 sm:gap-3 p-3 rounded-xl inline-flex font-medium text-sm sm:text-base">
                          <Mail size={16}/> quickwater@gmail.com
                        </a>
                      </div>
                      <div>
                        <h4 className="font-black text-white text-lg sm:text-xl mb-2 sm:mb-3">Phone</h4>
                        <div className="glass-capsule p-3 sm:p-4 space-y-2 border-white/10 text-sm sm:text-base">
                          <p className="text-gray-200 flex items-center justify-center md:justify-start gap-2 sm:gap-3"><Phone size={14}/> 9806790268</p>
                          <p className="text-gray-200 flex items-center justify-center md:justify-start gap-2 sm:gap-3"><Phone size={14}/> 6263220541</p>
                        </div>
                      </div>
                    </div>

                    <div className="space-y-6 sm:space-y-8 flex flex-col items-center md:items-start">
                      <div className="text-center md:text-left glass-capsule p-4 sm:p-5 w-full max-w-xs mx-auto md:mx-0">
                        <div className="flex items-center justify-center md:justify-start gap-1 mb-1 sm:mb-2">
                          <span className="text-3xl sm:text-4xl font-serif font-black text-[#E97A24] italic tracking-tighter drop-shadow-md">fssa</span>
                          <span className="text-3xl sm:text-4xl font-serif font-black text-blue-400 italic drop-shadow-md">i</span>
                          <div className="w-2.5 h-2.5 sm:w-3 sm:h-3 bg-green-400 rounded-full mt-[-10px] sm:mt-[-15px] shadow-[0_0_8px_rgba(74,222,128,0.8)]"></div>
                        </div>
                        <p className="font-bold text-gray-300 text-xs sm:text-sm">Lic. No 67826829728738</p>
                      </div>

                      <div className="w-full glass-capsule p-5 sm:p-6 max-w-sm mx-auto md:mx-0">
                        <h4 className="font-bold text-white mb-3 sm:mb-4 flex items-center justify-center md:justify-start gap-2 text-base sm:text-lg"><Info size={18} className="text-cyan-400"/> Quick Feedback</h4>
                        <textarea 
                          value={feedback}
                          onChange={(e) => setFeedback(e.target.value)}
                          placeholder="Tell us how we did..."
                          className="w-full glass-capsule p-3 sm:p-4 text-xs sm:text-sm text-white placeholder-gray-400 focus:outline-none focus:border-cyan-400 resize-none h-20 sm:h-24 shadow-[inset_0_2px_8px_rgba(0,0,0,0.4)] mb-3 border border-white/10"
                        ></textarea>
                        <button 
                          onClick={() => { alert('Thank you for your feedback! 💧'); setFeedback(''); }}
                          className="w-full liquid-button py-2.5 sm:py-3 text-white font-bold text-sm sm:text-base rounded-xl"
                        >
                          Submit
                        </button>
                      </div>
                    </div>
                  </div>
                  
                  <div className="text-center pt-6 sm:pt-8 border-t border-white/10 text-xs sm:text-sm text-gray-400 font-medium tracking-wide">
                    &copy; {new Date().getFullYear()} Quick Water. All rights reserved.
                  </div>
                </div>
              </footer>
            </div>
          );
        }

        const root = createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
