import React, { useState, useEffect } from 'react';
import { Plus, Search, Filter, Download, ArrowUpCircle, ArrowDownCircle, DollarSign, Calendar, User, Hash } from 'lucide-react';

const UPITracker = () => {
  const [transactions, setTransactions] = useState([]);
  const [showAddForm, setShowAddForm] = useState(false);
  const [searchTerm, setSearchTerm] = useState('');
  const [filterType, setFilterType] = useState('all');
  const [filterDateRange, setFilterDateRange] = useState('all');

  const [formData, setFormData] = useState({
    amount: '',
    type: 'sent',
    description: '',
    upiId: '',
    transactionId: '',
    date: new Date().toISOString().split('T')[0]
  });

  // Load sample transactions on component mount
  useEffect(() => {
    const sampleTransactions = [
      {
        id: 1,
        amount: 500,
        type: 'sent',
        description: 'Grocery Shopping',
        upiId: 'merchant@paytm',
        transactionId: 'TXN123456789',
        date: '2025-08-29',
        timestamp: new Date('2025-08-29T10:30:00').toISOString()
      },
      {
        id: 2,
        amount: 1200,
        type: 'received',
        description: 'Salary Payment',
        upiId: 'company@upi',
        transactionId: 'TXN987654321',
        date: '2025-08-28',
        timestamp: new Date('2025-08-28T14:20:00').toISOString()
      },
      {
        id: 3,
        amount: 250,
        type: 'sent',
        description: 'Coffee with friends',
        upiId: 'friend@gpay',
        transactionId: 'TXN456789123',
        date: '2025-08-27',
        timestamp: new Date('2025-08-27T16:45:00').toISOString()
      }
    ];
    setTransactions(sampleTransactions);
  }, []);

  const handleAddTransaction = () => {
    if (!formData.amount || !formData.description || !formData.upiId || !formData.transactionId) {
      alert('Please fill in all fields');
      return;
    }

    const newTransaction = {
      id: Date.now(),
      ...formData,
      amount: parseFloat(formData.amount),
      timestamp: new Date().toISOString()
    };
    
    setTransactions(prev => [newTransaction, ...prev]);
    setFormData({
      amount: '',
      type: 'sent',
      description: '',
      upiId: '',
      transactionId: '',
      date: new Date().toISOString().split('T')[0]
    });
    setShowAddForm(false);
  };

  const handleInputChange = (field, value) => {
    setFormData(prev => ({
      ...prev,
      [field]: value
    }));
  };

  // Filter transactions based on search and filters
  const filteredTransactions = transactions.filter(transaction => {
    const matchesSearch = transaction.description.toLowerCase().includes(searchTerm.toLowerCase()) ||
                         transaction.upiId.toLowerCase().includes(searchTerm.toLowerCase()) ||
                         transaction.transactionId.toLowerCase().includes(searchTerm.toLowerCase());
    
    const matchesType = filterType === 'all' || transaction.type === filterType;
    
    let matchesDate = true;
    if (filterDateRange === 'today') {
      matchesDate = transaction.date === new Date().toISOString().split('T')[0];
    } else if (filterDateRange === 'week') {
      const weekAgo = new Date();
      weekAgo.setDate(weekAgo.getDate() - 7);
      matchesDate = new Date(transaction.date) >= weekAgo;
    } else if (filterDateRange === 'month') {
      const monthAgo = new Date();
      monthAgo.setMonth(monthAgo.getMonth() - 1);
      matchesDate = new Date(transaction.date) >= monthAgo;
    }
    
    return matchesSearch && matchesType && matchesDate;
  });

  // Calculate statistics
  const totalSent = transactions.filter(t => t.type === 'sent').reduce((sum, t) => sum + t.amount, 0);
  const totalReceived = transactions.filter(t => t.type === 'received').reduce((sum, t) => sum + t.amount, 0);
  const balance = totalReceived - totalSent;

  const exportToCSV = () => {
    const headers = ['Date', 'Type', 'Amount', 'Description', 'UPI ID', 'Transaction ID'];
    const csvContent = [
      headers.join(','),
      ...filteredTransactions.map(t => [
        t.date,
        t.type,
        t.amount,
        `"${t.description}"`,
        t.upiId,
        t.transactionId
      ].join(','))
    ].join('\n');
    
    const blob = new Blob([csvContent], { type: 'text/csv' });
    const url = window.URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'upi-transactions.csv';
    a.click();
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 p-4">
      <div className="max-w-6xl mx-auto">
        {/* Header */}
        <div className="bg-white rounded-lg shadow-lg p-6 mb-6">
          <div className="flex justify-between items-center mb-6">
            <h1 className="text-3xl font-bold text-gray-800 flex items-center gap-2">
              <DollarSign className="text-blue-600" />
              UPI Transaction Tracker
            </h1>
            <button
              onClick={() => setShowAddForm(true)}
              className="bg-blue-600 text-white px-4 py-2 rounded-lg flex items-center gap-2 hover:bg-blue-700 transition-colors"
            >
              <Plus size={20} />
              Add Transaction
            </button>
          </div>

          {/* Statistics Cards */}
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
            <div className="bg-green-50 p-4 rounded-lg border-l-4 border-green-500">
              <div className="flex items-center justify-between">
                <div>
                  <p className="text-green-600 text-sm font-medium">Total Received</p>
                  <p className="text-2xl font-bold text-green-700">₹{totalReceived.toFixed(2)}</p>
                </div>
                <ArrowDownCircle className="text-green-500" size={32} />
              </div>
            </div>
            
            <div className="bg-red-50 p-4 rounded-lg border-l-4 border-red-500">
              <div className="flex items-center justify-between">
                <div>
                  <p className="text-red-600 text-sm font-medium">Total Sent</p>
                  <p className="text-2xl font-bold text-red-700">₹{totalSent.toFixed(2)}</p>
                </div>
                <ArrowUpCircle className="text-red-500" size={32} />
              </div>
            </div>
            
            <div className={`p-4 rounded-lg border-l-4 ${balance >= 0 ? 'bg-blue-50 border-blue-500' : 'bg-orange-50 border-orange-500'}`}>
              <div className="flex items-center justify-between">
                <div>
                  <p className={`text-sm font-medium ${balance >= 0 ? 'text-blue-600' : 'text-orange-600'}`}>Net Balance</p>
                  <p className={`text-2xl font-bold ${balance >= 0 ? 'text-blue-700' : 'text-orange-700'}`}>₹{balance.toFixed(2)}</p>
                </div>
                <DollarSign className={balance >= 0 ? 'text-blue-500' : 'text-orange-500'} size={32} />
              </div>
            </div>
          </div>
        </div>

        {/* Search and Filter Controls */}
        <div className="bg-white rounded-lg shadow-lg p-6 mb-6">
          <div className="flex flex-col lg:flex-row gap-4">
            <div className="flex-1 relative">
              <Search className="absolute left-3 top-3 text-gray-400" size={20} />
              <input
                type="text"
                placeholder="Search transactions..."
                value={searchTerm}
                onChange={(e) => setSearchTerm(e.target.value)}
                className="w-full pl-10 pr-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              />
            </div>
            
            <select
              value={filterType}
              onChange={(e) => setFilterType(e.target.value)}
              className="px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
            >
              <option value="all">All Types</option>
              <option value="sent">Sent</option>
              <option value="received">Received</option>
            </select>
            
            <select
              value={filterDateRange}
              onChange={(e) => setFilterDateRange(e.target.value)}
              className="px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
            >
              <option value="all">All Time</option>
              <option value="today">Today</option>
              <option value="week">This Week</option>
              <option value="month">This Month</option>
            </select>
            
            <button
              onClick={exportToCSV}
              className="px-4 py-2 bg-green-600 text-white rounded-lg flex items-center gap-2 hover:bg-green-700 transition-colors"
            >
              <Download size={20} />
              Export CSV
            </button>
          </div>
        </div>

        {/* Add Transaction Modal */}
        {showAddForm && (
          <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50">
            <div className="bg-white rounded-lg p-6 w-full max-w-md">
              <h2 className="text-xl font-bold mb-4">Add New Transaction</h2>
              <div className="space-y-4">
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">Amount (₹)</label>
                  <input
                    type="number"
                    value={formData.amount}
                    onChange={(e) => handleInputChange('amount', e.target.value)}
                    step="0.01"
                    className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                    placeholder="Enter amount"
                  />
                </div>
                
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">Type</label>
                  <select
                    value={formData.type}
                    onChange={(e) => handleInputChange('type', e.target.value)}
                    className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  >
                    <option value="sent">Sent</option>
                    <option value="received">Received</option>
                  </select>
                </div>
                
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">Description</label>
                  <input
                    type="text"
                    value={formData.description}
                    onChange={(e) => handleInputChange('description', e.target.value)}
                    className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                    placeholder="Transaction description"
                  />
                </div>
                
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">UPI ID</label>
                  <input
                    type="text"
                    value={formData.upiId}
                    onChange={(e) => handleInputChange('upiId', e.target.value)}
                    placeholder="example@paytm"
                    className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                </div>
                
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">Transaction ID</label>
                  <input
                    type="text"
                    value={formData.transactionId}
                    onChange={(e) => handleInputChange('transactionId', e.target.value)}
                    placeholder="TXN123456789"
                    className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                </div>
                
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">Date</label>
                  <input
                    type="date"
                    value={formData.date}
                    onChange={(e) => handleInputChange('date', e.target.value)}
                    className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                </div>
                
                <div className="flex gap-3 pt-4">
                  <button
                    onClick={handleAddTransaction}
                    className="flex-1 bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition-colors"
                  >
                    Add Transaction
                  </button>
                  <button
                    onClick={() => setShowAddForm(false)}
                    className="flex-1 bg-gray-300 text-gray-700 py-2 rounded-lg hover:bg-gray-400 transition-colors"
                  >
                    Cancel
                  </button>
                </div>
              </div>
            </div>
          </div>
        )}

        {/* Transactions List */}
        <div className="bg-white rounded-lg shadow-lg p-6">
          <div className="flex justify-between items-center mb-4">
            <h2 className="text-xl font-semibold text-gray-800">Transactions</h2>
            <span className="text-gray-600">{filteredTransactions.length} transactions</span>
          </div>
          
          {filteredTransactions.length === 0 ? (
            <div className="text-center py-12 text-gray-500">
              <DollarSign size={48} className="mx-auto mb-4 text-gray-300" />
              <p>No transactions found</p>
              {searchTerm || filterType !== 'all' || filterDateRange !== 'all' ? (
                <p className="text-sm mt-2">Try adjusting your search or filters</p>
              ) : (
                <p className="text-sm mt-2">Add your first transaction to get started</p>
              )}
            </div>
          ) : (
            <div className="space-y-4">
              {filteredTransactions.map((transaction) => (
                <div
                  key={transaction.id}
                  className="border border-gray-200 rounded-lg p-4 hover:shadow-md transition-shadow"
                >
                  <div className="flex items-start justify-between">
                    <div className="flex-1">
                      <div className="flex items-center gap-3 mb-2">
                        {transaction.type === 'sent' ? (
                          <ArrowUpCircle className="text-red-500" size={24} />
                        ) : (
                          <ArrowDownCircle className="text-green-500" size={24} />
                        )}
                        <div>
                          <h3 className="font-semibold text-gray-800">{transaction.description}</h3>
                          <p className="text-gray-600 text-sm flex items-center gap-1">
                            <User size={14} />
                            {transaction.upiId}
                          </p>
                        </div>
                      </div>
                      
                      <div className="ml-9 text-sm text-gray-600 space-y-1">
                        <p className="flex items-center gap-1">
                          <Hash size={14} />
                          {transaction.transactionId}
                        </p>
                        <p className="flex items-center gap-1">
                          <Calendar size={14} />
                          {new Date(transaction.date).toLocaleDateString('en-IN', {
                            year: 'numeric',
                            month: 'short',
                            day: 'numeric'
                          })}
                        </p>
                      </div>
                    </div>
                    
                    <div className="text-right">
                      <p className={`text-xl font-bold ${
                        transaction.type === 'sent' ? 'text-red-600' : 'text-green-600'
                      }`}>
                        {transaction.type === 'sent' ? '-' : '+'}₹{transaction.amount.toFixed(2)}
                      </p>
                      <p className="text-xs text-gray-500 capitalize">
                        {transaction.type}
                      </p>
                    </div>
                  </div>
                </div>
              ))}
            </div>
          )}
        </div>

        {/* Quick Stats Footer */}
        <div className="mt-6 bg-white rounded-lg shadow-lg p-4">
          <div className="flex justify-center items-center gap-8 text-sm text-gray-600">
            <span>Total Transactions: {transactions.length}</span>
            <span>Filtered: {filteredTransactions.length}</span>
            <span>Last Updated: {new Date().toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit' })}</span>
          </div>
        </div>
      </div>
    </div>
  );
};

export default UPITracker;
