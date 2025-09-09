This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.
import React, { useEffect, useMemo, useRef, useState } from "react";
import { motion } from "framer-motion";
import {
  Calendar as CalendarIcon,
  Upload,
  Search,
  Filter,
  Download,
  Plus,
  Edit3,
  Trash2,
  X,
  Users,
  Building2,
  Globe2,
  FileText,
  Save,
  Layers,
  ChevronLeft,
  ChevronRight,
  User as UserIcon,
  Settings,
  Shield,
  Zap,
  Link,
  CheckCircle,
  XCircle,
  Clock,
  PlayCircle,
  Wrench,
  Calendar,
} from "lucide-react";

// shadcn/ui components
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Badge } from "@/components/ui/badge";
import { Separator } from "@/components/ui/separator";
import { ScrollArea } from "@/components/ui/scroll-area";
import { Textarea } from "@/components/ui/textarea";
import { Checkbox } from "@/components/ui/checkbox";
import { DropdownMenu, DropdownMenuContent, DropdownMenuCheckboxItem, DropdownMenuTrigger, DropdownMenuLabel } from "@/components/ui/dropdown-menu";
import { Dialog, DialogTrigger, DialogContent, DialogHeader, DialogTitle, DialogFooter, DialogClose } from "@/components/ui/dialog";
import { Sheet, SheetContent, SheetHeader, SheetTitle, SheetTrigger, SheetFooter } from "@/components/ui/sheet";
import { Select, SelectTrigger, SelectContent, SelectItem, SelectValue } from "@/components/ui/select";
import { Tabs, TabsList, TabsTrigger, TabsContent } from "@/components/ui/tabs";

/**
 * Customer Engagement & Event Tool (single-file)
 * - Calendar overview (monthly) with simple event CRUD
 * - Upload material to a specific account (brochures, PDFs, etc.) with download links
 * - Filter accounts (SSE, Vattenfall, Hydro-Québec for now)
 * - Create accounts (dialog)
 * - Profile button (right sheet) for credentials/personal info/account type/department
 *
 * Data persists locally via localStorage so you can prototype directly in Lovable.
 */

// --- Types ---
type Account = { 
  id: string; 
  name: string; 
  key: string; 
  owner?: string; 
  region?: string; 
  industry?: string; 
  notes?: string; 
  important?: boolean; 
  materials: Array<{ 
    id: string; 
    filename: string; 
    size: number; 
    type: string; 
    createdAt: number; 
    blobUrl: string; 
    notes?: string 
  }> 
};

type Event = { 
  id: string; 
  title: string; 
  date: string; 
  allDay?: boolean; 
  accountKey?: string; 
  important?: boolean; 
  description?: string;
  status?: 'planned' | 'in-development' | 'ongoing' | 'finalised' | 'on-hold' | 'cancelled';
  materials?: Array<{ 
    id: string; 
    filename: string; 
    size: number; 
    type: string; 
    createdAt: number; 
    blobUrl: string; 
    notes?: string 
  }>
};

type Profile = { 
  name: string; 
  email: string; 
  accountType: string; 
  department: string; 
  role?: string 
};

// --- Constants ---
// Generate unique ID fallback for crypto.randomUUID
const generateId = () => crypto?.randomUUID?.() || Math.random().toString(36).slice(2) + Date.now().toString(36);

const DEFAULT_ACCOUNTS: Account[] = [
  { id: generateId(), name: "SSE", key: "SSE", owner: "Key Account – UK", region: "UK & IE", industry: "Utility", materials: [], notes: "Strategic; onshore & offshore opportunities", important: true },
  { id: generateId(), name: "Vattenfall", key: "VATTENFALL", owner: "Key Account – SE", region: "Nordics", industry: "Utility", materials: [], notes: "Multiple JV touchpoints", important: false },
  { id: generateId(), name: "Hydro‑Québec", key: "HYDRO_QC", owner: "Key Account – CA", region: "Canada", industry: "Utility", materials: [], notes: "Focus: grid & storage", important: false },
];

const FILTERABLE_KEYS = ["SSE", "VATTENFALL", "HYDRO_QC"] as const;

const LS_KEYS = {
  ACCOUNTS: "cvi.accounts.v1",
  EVENTS: "cvi.events.v1",
  PROFILE: "cvi.profile.v1",
} as const;

// --- Utilities ---
const saveLS = (k:string, v:any) => localStorage.setItem(k, JSON.stringify(v));
const loadLS = <T,>(k:string, fallback:T): T => {
  try { const raw = localStorage.getItem(k); return raw ? JSON.parse(raw) as T : fallback; } catch { return fallback; }
};

function formatSize(bytes:number){
  if (bytes < 1024) return `${bytes} B`;
  const kb = bytes/1024; if (kb < 1024) return `${kb.toFixed(1)} KB`;
  const mb = kb/1024; if (mb < 1024) return `${mb.toFixed(1)} MB`;
  const gb = mb/1024; return `${gb.toFixed(1)} GB`;
}

function toISODate(date = new Date()){
  const y = date.getFullYear();
  const m = `${date.getMonth()+1}`.padStart(2, "0");
  const d = `${date.getDate()}`.padStart(2, "0");
  return `${y}-${m}-${d}`;
}

function getMonthMatrix(year:number, month:number){
  // month: 0-11
  const first = new Date(year, month, 1);
  const startDay = (first.getDay()+6)%7; // make Monday=0
  const daysInMonth = new Date(year, month+1, 0).getDate();
  const prevDays = startDay;
  const total = Math.ceil((prevDays + daysInMonth)/7) * 7;
  const grid: Date[] = [];
  for(let i=0;i<total;i++){
    const day = new Date(year, month, i - prevDays + 1);
    grid.push(day);
  }
  return grid;
}

// --- Main component ---
export default function CustomerEngagementEventTool(){
  const [accounts, setAccounts] = useState<Account[]>(() => loadLS(LS_KEYS.ACCOUNTS, DEFAULT_ACCOUNTS));
  const [events, setEvents] = useState<Event[]>(() => loadLS<Event[]>(LS_KEYS.EVENTS, [
    { id: generateId(), title: "SSE Steering Committee", date: toISODate(new Date()), allDay: true, accountKey: "SSE", important: true, description: "Bring updated brochure + exec summary", status: 'planned' },
  ]));
  const [profile, setProfile] = useState<Profile>(() => loadLS<Profile>(LS_KEYS.PROFILE, { name: "", email: "", accountType: "Manager", department: "Customer Engagement" }));

  const [search, setSearch] = useState("");
  const [activeFilters, setActiveFilters] = useState<string[]>([...FILTERABLE_KEYS]);
  const [selectedAccountId, setSelectedAccountId] = useState<string | null>(accounts[0]?.id ?? null);

  const selectedAccount = useMemo(() => accounts.find(a => a.id === selectedAccountId) ?? null, [accounts, selectedAccountId]);

  useEffect(() => { saveLS(LS_KEYS.ACCOUNTS, accounts); }, [accounts]);
  useEffect(() => { saveLS(LS_KEYS.EVENTS, events); }, [events]);
  useEffect(() => { saveLS(LS_KEYS.PROFILE, profile); }, [profile]);

  // --- Derived lists ---
  const filteredAccounts = useMemo(() => {
    const q = search.trim().toLowerCase();
    return accounts
      .filter(a => activeFilters.includes(a.key))
      .filter(a => !q || [a.name, a.owner, a.region, a.industry, a.notes].join(" ").toLowerCase().includes(q));
  }, [accounts, activeFilters, search]);

  const todayISO = toISODate();

  // --- Handlers ---
  function addAccount(newAcc: Partial<Account>){
    const acc: Account = {
      id: generateId(),
      name: newAcc.name?.trim() || "New Account",
      key: (newAcc.key || (newAcc.name || "").toUpperCase().replace(/[^A-Z0-9]+/g, "_")).slice(0, 24),
      owner: newAcc.owner || "",
      region: newAcc.region || "",
      industry: newAcc.industry || "",
      notes: newAcc.notes || "",
      important: !!newAcc.important,
      materials: [],
    };
    setAccounts(prev => [...prev, acc]);
    setActiveFilters(prev => Array.from(new Set([...prev, acc.key])));
    setSelectedAccountId(acc.id);
  }

  function updateAccount(id:string, patch: Partial<Account>){
    setAccounts(prev => prev.map(a => a.id === id ? { ...a, ...patch } : a));
  }

  function deleteAccount(id:string){
    setAccounts(prev => prev.filter(a => a.id !== id));
    if (selectedAccountId === id){
      setSelectedAccountId(accounts.find(a => a.id !== id)?.id ?? null);
    }
  }

  async function handleUploadFiles(files: FileList){
    if (!selectedAccount) return;
    const additions: Account["materials"] = [];
    for (const file of Array.from(files)){
      const blobUrl = URL.createObjectURL(file);
      additions.push({ 
        id: generateId(), 
        filename: file.name, 
        size: file.size, 
        type: file.type, 
        createdAt: Date.now(), 
        blobUrl,
        notes: `Uploaded ${file.type || 'file'}`
      });
    }
    updateAccount(selectedAccount.id, { materials: [...selectedAccount.materials, ...additions]});
    
    // Show success feedback (simple alert for now)
    setTimeout(() => {
      alert(`Successfully uploaded ${additions.length} file(s) to ${selectedAccount.name}!`);
    }, 100);
  }

  function removeMaterial(materialId:string){
    if (!selectedAccount) return;
    updateAccount(selectedAccount.id, { materials: selectedAccount.materials.filter(m => m.id !== materialId) });
  }

  function addEvent(e: Omit<Event, "id">){
    setEvents(prev => [...prev, { id: generateId(), materials: [], ...e }]);
  }
  function deleteEvent(id:string){ setEvents(prev => prev.filter(ev => ev.id !== id)); }
  
  function updateEvent(id: string, patch: Partial<Event>) {
    setEvents(prev => prev.map(e => e.id === id ? { ...e, ...patch } : e));
  }

  async function handleUploadEventFiles(eventId: string, files: FileList) {
    const event = events.find(e => e.id === eventId);
    if (!event) return;
    
    const additions: Event["materials"] = [];
    for (const file of Array.from(files)) {
      const blobUrl = URL.createObjectURL(file);
      additions.push({
        id: generateId(),
        filename: file.name,
        size: file.size,
        type: file.type,
        createdAt: Date.now(),
        blobUrl,
        notes: `Uploaded ${file.type || 'file'}`
      });
    }
    
    updateEvent(eventId, { materials: [...(event.materials || []), ...additions] });
    
    setTimeout(() => {
      alert(`Successfully uploaded ${additions.length} file(s) to event "${event.title}"!`);
    }, 100);
  }

  function removeEventMaterial(eventId: string, materialId: string) {
    const event = events.find(e => e.id === eventId);
    if (!event) return;
    updateEvent(eventId, { materials: (event.materials || []).filter(m => m.id !== materialId) });
  }

  // --- Calendar state ---
  const [cursor, setCursor] = useState(() => { const d = new Date(); return { y: d.getFullYear(), m: d.getMonth() };});
  const grid = useMemo(() => getMonthMatrix(cursor.y, cursor.m), [cursor]);
  const cursorLabel = useMemo(() => new Date(cursor.y, cursor.m, 1).toLocaleString(undefined, { month: "long", year: "numeric" }), [cursor]);

  const eventsByDate = useMemo(() => {
    const map = new Map<string, Event[]>();
    for (const ev of events){
      if (!map.has(ev.date)) map.set(ev.date, []);
      map.get(ev.date)!.push(ev);
    }
    return map;
  }, [events]);

  // --- UI helpers ---
  function FilterMenu(){
    return (
      <DropdownMenu>
        <DropdownMenuTrigger asChild>
          <Button variant="outline" className="gap-2"><Filter className="h-4 w-4"/>Filters</Button>
        </DropdownMenuTrigger>
        <DropdownMenuContent align="start" className="w-56">
          <DropdownMenuLabel>Accounts</DropdownMenuLabel>
          {FILTERABLE_KEYS.map(k => (
            <DropdownMenuCheckboxItem
              key={k}
              checked={activeFilters.includes(k)}
              onCheckedChange={(v) => {
                setActiveFilters(prev => v ? Array.from(new Set([...prev, k])) : prev.filter(x => x !== k));
              }}
            >{k === "HYDRO_QC" ? "Hydro‑Québec" : (k === "VATTENFALL" ? "Vattenfall" : "SSE")}</DropdownMenuCheckboxItem>
          ))}
        </DropdownMenuContent>
      </DropdownMenu>
    );
  }

  function ProfileSheet(){
    const [draft, setDraft] = useState(profile);
    const [showAdmin, setShowAdmin] = useState(false);
    const [showUserManagement, setShowUserManagement] = useState(false);
    const [showIntegrations, setShowIntegrations] = useState(false);
    const [newUserForm, setNewUserForm] = useState({ name: '', email: '', role: 'Standard', department: 'Customer Engagement' });
    useEffect(() => setDraft(profile), [profile]);

    if (showUserManagement) {
      return (
        <Sheet>
          <SheetTrigger asChild>
            <Button variant="ghost" className="gap-2"><UserIcon className="h-5 w-5"/>Profile</Button>
          </SheetTrigger>
          <SheetContent side="right" className="sm:max-w-lg">
            <SheetHeader>
              <div className="flex items-center justify-between">
                <SheetTitle className="flex items-center gap-2"><Users className="h-5 w-5"/>User Management</SheetTitle>
                <Button variant="ghost" size="sm" onClick={() => setShowUserManagement(false)}>Back to Profile</Button>
              </div>
            </SheetHeader>
            <div className="mt-6 space-y-6">
              <Card>
                <CardHeader>
                  <CardTitle className="flex items-center gap-2">
                    <Plus className="h-5 w-5"/>
                    Create New User
                  </CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="grid gap-2">
                    <Label>Full Name</Label>
                    <Input 
                      value={newUserForm.name} 
                      onChange={e => setNewUserForm({...newUserForm, name: e.target.value})}
                      placeholder="John Doe"
                    />
                  </div>
                  <div className="grid gap-2">
                    <Label>Email</Label>
                    <Input 
                      type="email"
                      value={newUserForm.email} 
                      onChange={e => setNewUserForm({...newUserForm, email: e.target.value})}
                      placeholder="john.doe@company.com"
                    />
                  </div>
                  <div className="grid gap-2">
                    <Label>Role</Label>
                    <Select value={newUserForm.role} onValueChange={(v) => setNewUserForm({...newUserForm, role: v})}>
                      <SelectTrigger>
                        <SelectValue/>
                      </SelectTrigger>
                      <SelectContent>
                        <SelectItem value="Standard">Standard User</SelectItem>
                        <SelectItem value="Manager">Manager</SelectItem>
                        <SelectItem value="Admin">Administrator</SelectItem>
                      </SelectContent>
                    </Select>
                  </div>
                  <div className="grid gap-2">
                    <Label>Department</Label>
                    <Select value={newUserForm.department} onValueChange={(v) => setNewUserForm({...newUserForm, department: v})}>
                      <SelectTrigger>
                        <SelectValue/>
                      </SelectTrigger>
                      <SelectContent>
                        <SelectItem value="Customer Engagement">Customer Engagement</SelectItem>
                        <SelectItem value="Sales">Sales</SelectItem>
                        <SelectItem value="Marketing">Marketing</SelectItem>
                        <SelectItem value="ABM">ABM</SelectItem>
                        <SelectItem value="Events">Events</SelectItem>
                        <SelectItem value="IT">IT</SelectItem>
                      </SelectContent>
                    </Select>
                  </div>
                  <Button 
                    className="w-full" 
                    onClick={() => {
                      // Simulate user creation
                      setTimeout(() => {
                        alert(`User ${newUserForm.name} created successfully! Invitation email sent to ${newUserForm.email}`);
                        setNewUserForm({ name: '', email: '', role: 'Standard', department: 'Customer Engagement' });
                      }, 100);
                    }}
                    disabled={!newUserForm.name || !newUserForm.email}
                  >
                    Create User & Send Invitation
                  </Button>
                </CardContent>
              </Card>

              <Card>
                <CardHeader>
                  <CardTitle className="text-base">Active Users</CardTitle>
                </CardHeader>
                <CardContent className="space-y-3">
                  {[
                    { name: 'Sarah Johnson', email: 'sarah.johnson@company.com', role: 'Admin', status: 'Active' },
                    { name: 'Mike Chen', email: 'mike.chen@company.com', role: 'Manager', status: 'Active' },
                    { name: 'Emma Wilson', email: 'emma.wilson@company.com', role: 'Standard', status: 'Pending' }
                  ].map((user, i) => (
                    <div key={i} className="flex items-center justify-between p-3 border rounded">
                      <div>
                        <div className="font-medium">{user.name}</div>
                        <div className="text-sm text-muted-foreground">{user.email}</div>
                      </div>
                      <div className="text-right">
                        <Badge variant={user.status === 'Active' ? 'secondary' : 'outline'}>{user.status}</Badge>
                        <div className="text-xs text-muted-foreground mt-1">{user.role}</div>
                      </div>
                    </div>
                  ))}
                </CardContent>
              </Card>
            </div>
          </SheetContent>
        </Sheet>
      );
    }

    if (showIntegrations) {
      return (
        <Sheet>
          <SheetTrigger asChild>
            <Button variant="ghost" className="gap-2"><UserIcon className="h-5 w-5"/>Profile</Button>
          </SheetTrigger>
          <SheetContent side="right" className="sm:max-w-lg">
            <SheetHeader>
              <div className="flex items-center justify-between">
                <SheetTitle className="flex items-center gap-2"><Settings className="h-5 w-5"/>Integrations & Security</SheetTitle>
                <Button variant="ghost" size="sm" onClick={() => setShowIntegrations(false)}>Back to Profile</Button>
              </div>
            </SheetHeader>
            <div className="mt-6 space-y-6">
              <Card>
                <CardHeader>
                  <CardTitle className="flex items-center gap-2">
                    <Shield className="h-5 w-5"/>
                    Single Sign-On (SSO)
                  </CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="flex items-center gap-2 p-3 bg-green-50 border border-green-200 rounded-lg">
                    <CheckCircle className="h-5 w-5 text-green-600"/>
                    <span className="text-sm">Azure AD SSO Enabled</span>
                  </div>
                  
                  <div className="space-y-3">
                    <div className="grid gap-2">
                      <Label>SSO Domain</Label>
                      <Input value="company.onmicrosoft.com" readOnly className="bg-muted"/>
                    </div>
                    <div className="grid gap-2">
                      <Label>SAML Endpoint</Label>
                      <Input value="https://login.microsoftonline.com/..." readOnly className="bg-muted"/>
                    </div>
                    <div className="flex items-center justify-between p-2 border rounded">
                      <span className="text-sm">Require SSO for all users</span>
                      <Badge variant="secondary">Active</Badge>
                    </div>
                    <div className="flex items-center justify-between p-2 border rounded">
                      <span className="text-sm">Auto-provision new users</span>
                      <Badge variant="secondary">Active</Badge>
                    </div>
                  </div>

                  <Button variant="outline" className="w-full">
                    Configure SSO Settings
                  </Button>
                </CardContent>
              </Card>

              <Card>
                <CardHeader>
                  <CardTitle className="flex items-center gap-2">
                    <Zap className="h-5 w-5"/>
                    Salesforce Integration
                  </CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="flex items-center gap-2 p-3 bg-green-50 border border-green-200 rounded-lg">
                    <CheckCircle className="h-5 w-5 text-green-600"/>
                    <span className="text-sm">Connected to Salesforce Production</span>
                  </div>
                  
                  <div className="space-y-3">
                    <div className="grid gap-2">
                      <Label>Salesforce Org ID</Label>
                      <Input value="00D5j000002qK8TEAU" readOnly className="bg-muted"/>
                    </div>
                    <div className="grid gap-2">
                      <Label>Connected App</Label>
                      <Input value="Customer Engagement Tool" readOnly className="bg-muted"/>
                    </div>
                    <div className="flex items-center justify-between p-2 border rounded">
                      <span className="text-sm">Sync accounts to Salesforce</span>
                      <Badge variant="secondary">Active</Badge>
                    </div>
                    <div className="flex items-center justify-between p-2 border rounded">
                      <span className="text-sm">Auto-create campaigns from events</span>
                      <Badge variant="secondary">Active</Badge>
                    </div>
                    <div className="flex items-center justify-between p-2 border rounded">
                      <span className="text-sm">Sync materials to Salesforce Files</span>
                      <Badge variant="outline">Disabled</Badge>
                    </div>
                  </div>

                  <div className="grid grid-cols-2 gap-2">
                    <Button variant="outline" size="sm">Test Connection</Button>
                    <Button variant="outline" size="sm">Sync Now</Button>
                  </div>
                </CardContent>
              </Card>

              <Card>
                <CardHeader>
                  <CardTitle className="text-base">Available Integrations</CardTitle>
                </CardHeader>
                <CardContent className="space-y-3">
                  {[
                    { name: 'Microsoft Teams', status: 'Available', icon: '💬' },
                    { name: 'Slack', status: 'Available', icon: '💬' },
                    { name: 'HubSpot', status: 'Coming Soon', icon: '📊' },
                    { name: 'Pipedrive', status: 'Coming Soon', icon: '🔄' }
                  ].map((integration, i) => (
                    <div key={i} className="flex items-center justify-between p-2 border rounded">
                      <div className="flex items-center gap-2">
                        <span>{integration.icon}</span>
                        <span className="text-sm">{integration.name}</span>
                      </div>
                      <Badge variant={integration.status === 'Available' ? 'secondary' : 'outline'}>
                        {integration.status}
                      </Badge>
                    </div>
                  ))}
                </CardContent>
              </Card>
            </div>
          </SheetContent>
        </Sheet>
      );
    }

    if (showAdmin) {
      return (
        <Sheet>
          <SheetTrigger asChild>
            <Button variant="ghost" className="gap-2"><UserIcon className="h-5 w-5"/>Profile</Button>
          </SheetTrigger>
          <SheetContent side="right" className="sm:max-w-lg">
            <SheetHeader>
              <div className="flex items-center justify-between">
                <SheetTitle className="flex items-center gap-2"><Shield className="h-5 w-5"/>Admin Panel</SheetTitle>
                <Button variant="ghost" size="sm" onClick={() => setShowAdmin(false)}>Back to Profile</Button>
              </div>
            </SheetHeader>
            <div className="mt-6 space-y-6">
              <Card>
                <CardHeader>
                  <CardTitle className="flex items-center gap-2">
                    <Zap className="h-5 w-5"/>
                    Salesforce Integration
                  </CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="flex items-center gap-2 p-3 bg-green-50 border border-green-200 rounded-lg">
                    <CheckCircle className="h-5 w-5 text-green-600"/>
                    <span className="text-sm">Connected to Salesforce Campaigns</span>
                  </div>
                  
                  <div className="space-y-3">
                    <div className="flex items-center justify-between p-2 border rounded">
                      <span className="text-sm">Sync events to campaigns</span>
                      <Badge variant="secondary">Active</Badge>
                    </div>
                    <div className="flex items-center justify-between p-2 border rounded">
                      <span className="text-sm">Auto-create leads from accounts</span>
                      <Badge variant="outline">Disabled</Badge>
                    </div>
                    <div className="flex items-center justify-between p-2 border rounded">
                      <span className="text-sm">Material sync to Salesforce Files</span>
                      <Badge variant="secondary">Active</Badge>
                    </div>
                  </div>

                  <div className="grid gap-2">
                    <Label>Salesforce Instance URL</Label>
                    <Input value="https://yourcompany.salesforce.com" readOnly className="bg-muted"/>
                  </div>
                  
                  <div className="grid gap-2">
                    <Label>Campaign Sync Settings</Label>
                    <Select defaultValue="all">
                      <SelectTrigger>
                        <SelectValue/>
                      </SelectTrigger>
                      <SelectContent>
                        <SelectItem value="all">Sync all events as campaigns</SelectItem>
                        <SelectItem value="important">Important events only</SelectItem>
                        <SelectItem value="manual">Manual selection</SelectItem>
                      </SelectContent>
                    </Select>
                  </div>

                  <Button className="w-full gap-2">
                    <Link className="h-4 w-4"/>
                    Reconnect to Salesforce
                  </Button>
                </CardContent>
              </Card>

              <Card>
                <CardHeader>
                  <CardTitle className="text-base">Integration Guide</CardTitle>
                </CardHeader>
                <CardContent className="space-y-3 text-sm text-muted-foreground">
                  <div>
                    <strong>Setup Instructions:</strong>
                    <ol className="mt-2 ml-4 list-decimal space-y-1">
                      <li>Install Salesforce Connected App</li>
                      <li>Configure OAuth permissions</li>
                      <li>Map custom fields for event data</li>
                      <li>Set up automated workflows</li>
                    </ol>
                  </div>
                  
                  <div>
                    <strong>Available Integrations:</strong>
                    <ul className="mt-2 ml-4 list-disc space-y-1">
                      <li>HubSpot Marketing Hub</li>
                      <li>Microsoft Dynamics 365</li>
                      <li>Pipedrive CRM</li>
                      <li>Marketo Engage</li>
                    </ul>
                  </div>
                </CardContent>
              </Card>
            </div>
          </SheetContent>
        </Sheet>
      );
    }

    return (
      <Sheet>
        <SheetTrigger asChild>
          <Button variant="ghost" className="gap-2"><UserIcon className="h-5 w-5"/>Profile</Button>
        </SheetTrigger>
        <SheetContent side="right" className="sm:max-w-md">
          <SheetHeader>
            <div className="flex items-center justify-between">
              <SheetTitle className="flex items-center gap-2"><Settings className="h-5 w-5"/>Your profile</SheetTitle>
              <div className="flex gap-1">
                {(draft.accountType === 'Admin' || draft.accountType === 'Manager') && (
                  <>
                    <Button variant="ghost" size="sm" onClick={() => setShowUserManagement(true)} className="gap-1">
                      <Users className="h-4 w-4"/>Users
                    </Button>
                    <Button variant="ghost" size="sm" onClick={() => setShowIntegrations(true)} className="gap-1">
                      <Settings className="h-4 w-4"/>Integrations
                    </Button>
                    <Button variant="ghost" size="sm" onClick={() => setShowAdmin(true)} className="gap-1">
                      <Shield className="h-4 w-4"/>Admin
                    </Button>
                  </>
                )}
              </div>
            </div>
          </SheetHeader>
          <div className="mt-6 space-y-4">
            <div className="grid gap-2">
              <Label htmlFor="name">Name</Label>
              <Input id="name" value={draft.name} onChange={e=>setDraft({...draft, name:e.target.value})} placeholder="Jane Doe"/>
            </div>
            <div className="grid gap-2">
              <Label htmlFor="email">Email</Label>
              <Input id="email" type="email" value={draft.email} onChange={e=>setDraft({...draft, email:e.target.value})} placeholder="jane@company.com"/>
            </div>
            <div className="grid gap-2">
              <Label>Account type</Label>
              <Select value={draft.accountType} onValueChange={(v)=>setDraft({...draft, accountType:v})}>
                <SelectTrigger><SelectValue placeholder="Select type"/></SelectTrigger>
                <SelectContent>
                  <SelectItem value="Standard">Standard</SelectItem>
                  <SelectItem value="Manager">Manager</SelectItem>
                  <SelectItem value="Admin">Admin</SelectItem>
                </SelectContent>
              </Select>
            </div>
            <div className="grid gap-2">
              <Label>Department</Label>
              <Select value={draft.department} onValueChange={(v)=>setDraft({...draft, department:v})}>
                <SelectTrigger><SelectValue placeholder="Select"/></SelectTrigger>
                <SelectContent>
                  <SelectItem value="Customer Engagement">Customer Engagement</SelectItem>
                  <SelectItem value="Sales">Sales</SelectItem>
                  <SelectItem value="Marketing">Marketing</SelectItem>
                  <SelectItem value="ABM">ABM</SelectItem>
                  <SelectItem value="Events">Events</SelectItem>
                </SelectContent>
              </Select>
            </div>
            <div className="grid gap-2">
              <Label htmlFor="role">Role (optional)</Label>
              <Input id="role" value={draft.role || ""} onChange={e=>setDraft({...draft, role:e.target.value})} placeholder="KAM / Event Lead"/>
            </div>
          </div>
          <SheetFooter className="mt-6">
            <div className="flex items-center gap-2 ml-auto">
              <Button variant="outline" onClick={()=>setDraft(profile)}>Reset</Button>
              <Button onClick={()=>setProfile(draft)} className="gap-2"><Save className="h-4 w-4"/>Save</Button>
            </div>
          </SheetFooter>
        </SheetContent>
      </Sheet>
    );
  }

  function CreateAccountDialog(){
    const [open, setOpen] = useState(false);
    const [form, setForm] = useState<Partial<Account>>({ name: "", owner: "", region: "", industry: "", key: "", notes: "" });

    return (
      <Dialog open={open} onOpenChange={setOpen}>
        <DialogTrigger asChild>
          <Button className="gap-2"><Plus className="h-4 w-4"/>New account</Button>
        </DialogTrigger>
        <DialogContent>
          <DialogHeader>
            <DialogTitle>Create account</DialogTitle>
          </DialogHeader>
          <div className="grid gap-3 pt-2">
            <div className="grid gap-2">
              <Label>Name</Label>
              <Input value={form.name || ""} onChange={e=>setForm(f=>({...f, name:e.target.value}))} placeholder="e.g. Ørsted"/>
            </div>
            <div className="grid gap-2">
              <Label>Account key (optional)</Label>
              <Input value={form.key || ""} onChange={e=>setForm(f=>({...f, key:e.target.value}))} placeholder="Automatic if empty"/>
            </div>
            <div className="grid grid-cols-2 gap-3">
              <div className="grid gap-2">
                <Label>Owner</Label>
                <Input value={form.owner || ""} onChange={e=>setForm(f=>({...f, owner:e.target.value}))} placeholder="KAM / Region"/>
              </div>
              <div className="grid gap-2">
                <Label>Region</Label>
                <Input value={form.region || ""} onChange={e=>setForm(f=>({...f, region:e.target.value}))} placeholder="Nordics / UK / NA"/>
              </div>
            </div>
            <div className="grid grid-cols-2 gap-3">
              <div className="grid gap-2">
                <Label>Industry</Label>
                <Input value={form.industry || ""} onChange={e=>setForm(f=>({...f, industry:e.target.value}))} placeholder="Utility / IPP / Grid"/>
              </div>
              <div className="flex items-end gap-2">
                <Checkbox id="important" checked={!!form.important} onCheckedChange={(v)=>setForm(f=>({...f, important: !!v}))}/>
                <Label htmlFor="important">Mark as important</Label>
              </div>
            </div>
            <div className="grid gap-2">
              <Label>Notes</Label>
              <Textarea value={form.notes || ""} onChange={e=>setForm(f=>({...f, notes:e.target.value}))} placeholder="Context, stakeholders, upcoming milestones..."/>
            </div>
          </div>
          <DialogFooter className="mt-4">
            <DialogClose asChild>
              <Button variant="ghost">Cancel</Button>
            </DialogClose>
            <Button onClick={()=>{ addAccount(form); setOpen(false); }}>Create</Button>
          </DialogFooter>
        </DialogContent>
      </Dialog>
    );
  }

  function AccountList(){
    return (
      <Card className="h-full">
        <CardHeader className="pb-2">
          <CardTitle className="text-lg">Accounts</CardTitle>
        </CardHeader>
        <CardContent className="pt-0">
          <ScrollArea className="h-[520px] pr-2">
            <div className="space-y-2">
              {filteredAccounts.map(acc => (
                <motion.div key={acc.id} layout initial={{opacity:0, y:4}} animate={{opacity:1, y:0}}>
                  <button
                    onClick={()=>setSelectedAccountId(acc.id)}
                    className={`w-full text-left rounded-2xl p-3 border hover:shadow-sm transition ${selectedAccountId===acc.id ? 'border-primary bg-primary/5' : 'border-muted'}`}
                  >
                    <div className="flex items-center justify-between">
                      <div className="font-medium flex items-center gap-2">
                        <Building2 className="h-4 w-4"/>{acc.name}
                        {acc.important && <Badge variant="destructive">Important</Badge>}
                      </div>
                      <div className="text-xs text-muted-foreground">{acc.region}</div>
                    </div>
                    <div className="mt-1 text-sm text-muted-foreground line-clamp-1">{acc.notes}</div>
                    <div className="mt-2 flex gap-2 flex-wrap">
                      <Badge variant="secondary" className="rounded-full">{acc.owner || '—'}</Badge>
                      <Badge variant="outline" className="rounded-full">{acc.industry || '—'}</Badge>
                      <Badge variant="outline" className="rounded-full">{acc.key}</Badge>
                    </div>
                  </button>
                </motion.div>
              ))}
              {filteredAccounts.length === 0 && (
                <div className="text-sm text-muted-foreground p-4">No accounts match your filters/search.</div>
              )}
            </div>
          </ScrollArea>
        </CardContent>
      </Card>
    );
  }

  function AccountDetail(){
    if (!selectedAccount) return (
      <Card className="h-full"><CardContent className="py-10 text-center text-muted-foreground">Select an account to view details.</CardContent></Card>
    );
    const acc = selectedAccount;
    return (
      <Card className="h-full">
        <CardHeader className="pb-2">
          <div className="flex items-center justify-between">
            <CardTitle className="text-lg flex items-center gap-2"><Users className="h-4 w-4"/>{acc.name}</CardTitle>
            <div className="flex items-center gap-2">
              <Button variant="outline" size="icon" onClick={()=>updateAccount(acc.id, { important: !acc.important })}>
                {acc.important ? <X className="h-4 w-4"/> : <Layers className="h-4 w-4"/>}
              </Button>
              <Button variant="destructive" size="icon" onClick={()=>deleteAccount(acc.id)}><Trash2 className="h-4 w-4"/></Button>
            </div>
          </div>
          <div className="text-sm text-muted-foreground">{acc.owner || '—'} · {acc.region || '—'} · {acc.industry || '—'}</div>
        </CardHeader>
        <CardContent className="pt-0">
          <Tabs defaultValue="materials">
            <TabsList className="mb-2">
              <TabsTrigger value="materials">Materials</TabsTrigger>
              <TabsTrigger value="about">About</TabsTrigger>
            </TabsList>
            <TabsContent value="materials">
              <div className="flex items-center justify-between mb-3">
                <div className="text-sm text-muted-foreground">Upload brochures, briefs, decks, etc. These stay attached to <span className="font-medium">{acc.name}</span>.</div>
                <div className="relative">
                  <input 
                    id={`upload-${acc.id}`}
                    className="hidden" 
                    type="file" 
                    multiple 
                    accept=".pdf,.doc,.docx,.ppt,.pptx,.jpg,.jpeg,.png,.zip,.txt"
                    onChange={(e) => e.target.files && handleUploadFiles(e.target.files)} 
                  />
                  <Button 
                    size="sm" 
                    className="gap-2" 
                    onClick={() => {
                      document.getElementById(`upload-${acc.id}`)?.click();
                    }}
                  >
                    <Upload className="h-4 w-4"/>Upload Files
                  </Button>
                </div>
              </div>
              <Separator/>
                <div className="mt-3 grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-3">
                 {acc.materials.slice().sort((a,b)=>(b.createdAt||0)-(a.createdAt||0)).map(m => (
                   <Card key={m.id} className="border-dashed hover:shadow-md transition-shadow">
                     <CardHeader className="pb-2">
                       <CardTitle className="text-base flex items-center gap-2">
                         <FileText className="h-4 w-4 text-primary"/>
                         <span className="truncate">{m.filename}</span>
                       </CardTitle>
                     </CardHeader>
                     <CardContent className="pt-0">
                       <div className="text-xs text-muted-foreground mb-2">
                         {formatSize(m.size)} · {new Date(m.createdAt).toLocaleString()}
                       </div>
                       {m.type && (
                         <Badge variant="outline" className="text-xs mb-2">
                           {m.type.split('/')[1]?.toUpperCase() || m.type}
                         </Badge>
                       )}
                       
                        {/* Preview Section */}
                        {m.type?.includes('pdf') ? (
                          <Dialog>
                            <DialogTrigger asChild>
                              <div className="mb-3 cursor-pointer hover:opacity-80 transition-opacity">
                                <iframe 
                                  src={m.blobUrl} 
                                  className="w-full h-32 border rounded pointer-events-none"
                                  title={`Preview of ${m.filename}`}
                                />
                              </div>
                            </DialogTrigger>
                            <DialogContent className="max-w-4xl max-h-[80vh]">
                              <DialogHeader>
                                <DialogTitle>{m.filename}</DialogTitle>
                              </DialogHeader>
                              <div className="mt-4">
                                <iframe 
                                  src={m.blobUrl} 
                                  className="w-full h-96 border rounded"
                                  title={`Full preview of ${m.filename}`}
                                />
                              </div>
                            </DialogContent>
                          </Dialog>
                        ) : m.type?.startsWith('image/') ? (
                          <Dialog>
                            <DialogTrigger asChild>
                              <div className="mb-3 cursor-pointer hover:opacity-80 transition-opacity">
                                <img 
                                  src={m.blobUrl} 
                                  alt={m.filename}
                                  className="w-full h-32 object-cover border rounded"
                                />
                              </div>
                            </DialogTrigger>
                            <DialogContent className="max-w-4xl max-h-[80vh]">
                              <DialogHeader>
                                <DialogTitle>{m.filename}</DialogTitle>
                              </DialogHeader>
                              <div className="mt-4">
                                <img 
                                  src={m.blobUrl} 
                                  alt={m.filename}
                                  className="w-full max-h-96 object-contain border rounded"
                                />
                              </div>
                            </DialogContent>
                          </Dialog>
                        ) : (
                          <div className="mb-3 flex items-center justify-center h-32 border rounded bg-muted/20">
                            <FileText className="h-8 w-8 text-muted-foreground"/>
                          </div>
                        )}
                        
                        <div className="flex items-center gap-2">
                          <a href={m.blobUrl} download={m.filename} className="inline-flex">
                            <Button variant="outline" size="sm" className="gap-2">
                              <Download className="h-4 w-4"/>Download
                            </Button>
                          </a>
                          <Button variant="ghost" size="sm" onClick={()=>removeMaterial(m.id)} className="text-destructive hover:text-destructive">
                            Remove
                          </Button>
                        </div>
                     </CardContent>
                   </Card>
                 ))}
                {acc.materials.length === 0 && (
                  <div className="text-sm text-muted-foreground p-4">No materials uploaded yet.</div>
                )}
              </div>
            </TabsContent>
            <TabsContent value="about">
              <div className="grid gap-3 max-w-2xl">
                <div className="grid gap-2">
                  <Label>Owner</Label>
                  <Input value={acc.owner || ''} onChange={(e)=>updateAccount(acc.id,{ owner:e.target.value })} />
                </div>
                <div className="grid gap-2">
                  <Label>Region</Label>
                  <Input value={acc.region || ''} onChange={(e)=>updateAccount(acc.id,{ region:e.target.value })} />
                </div>
                <div className="grid gap-2">
                  <Label>Industry</Label>
                  <Input value={acc.industry || ''} onChange={(e)=>updateAccount(acc.id,{ industry:e.target.value })} />
                </div>
                <div className="grid gap-2">
                  <Label>Notes</Label>
                  <Textarea value={acc.notes || ''} onChange={(e)=>updateAccount(acc.id,{ notes:e.target.value })} />
                </div>
              </div>
            </TabsContent>
          </Tabs>
        </CardContent>
      </Card>
    );
  }

  function CalendarView(){
    const isToday = (d:Date) => toISODate(d) === todayISO;
    const inMonth = (d:Date) => d.getMonth() === cursor.m && d.getFullYear() === cursor.y;

    const [newTitle, setNewTitle] = useState("");
    const [newDate, setNewDate] = useState<string>(toISODate(new Date(cursor.y, cursor.m, 1)));
    const [newAccountKey, setNewAccountKey] = useState<string>("");
    const [newImportant, setNewImportant] = useState(false);
    const [newStatus, setNewStatus] = useState<Event['status']>('planned');
    const [selectedEvent, setSelectedEvent] = useState<Event | null>(null);
    const [draggedEvent, setDraggedEvent] = useState<Event | null>(null);

    const getStatusIcon = (status: Event['status']) => {
      switch (status) {
        case 'finalised': return <CheckCircle className="h-3 w-3 text-green-600"/>;
        case 'cancelled': return <XCircle className="h-3 w-3 text-red-600"/>;
        case 'on-hold': return <Clock className="h-3 w-3 text-yellow-600"/>;
        case 'ongoing': return <PlayCircle className="h-3 w-3 text-blue-600"/>;
        case 'in-development': return <Wrench className="h-3 w-3 text-purple-600"/>;
        case 'planned':
        default: return <Calendar className="h-3 w-3 text-gray-600"/>;
      }
    };

    const getStatusColor = (status: Event['status']) => {
      switch (status) {
        case 'finalised': return 'border-green-200 bg-green-50';
        case 'cancelled': return 'border-red-200 bg-red-50';
        case 'on-hold': return 'border-yellow-200 bg-yellow-50';
        case 'ongoing': return 'border-blue-200 bg-blue-50';
        case 'in-development': return 'border-purple-200 bg-purple-50';
        case 'planned':
        default: return 'border-gray-200 bg-gray-50';
      }
    };

    const monthEvents = useMemo(() => events.filter(ev => {
      const d = new Date(ev.date);
      return d.getMonth() === cursor.m && d.getFullYear() === cursor.y;
    }), [events, cursor]);

    return (
      <Card className="h-full">
        <CardHeader className="pb-2">
          <div className="flex items-center justify-between">
            <CardTitle className="text-lg flex items-center gap-2"><CalendarIcon className="h-4 w-4"/>Calendar</CardTitle>
            <div className="flex items-center gap-2">
              <Button variant="outline" size="icon" onClick={()=>setCursor(c=>({ y: c.m===0?c.y-1:c.y, m: c.m===0?11:c.m-1 }))}><ChevronLeft className="h-4 w-4"/></Button>
              <div className="w-36 text-center text-sm font-medium">{cursorLabel}</div>
              <Button variant="outline" size="icon" onClick={()=>setCursor(c=>({ y: c.m===11?c.y+1:c.y, m: c.m===11?0:c.m+1 }))}><ChevronRight className="h-4 w-4"/></Button>
              <Button variant="ghost" onClick={()=>{ const d = new Date(); setCursor({ y:d.getFullYear(), m:d.getMonth() }); }}>Today</Button>
            </div>
          </div>
        </CardHeader>
        <CardContent className="pt-0">
          <div className="grid grid-cols-7 gap-2 text-xs text-muted-foreground mb-2">
            {["Mon","Tue","Wed","Thu","Fri","Sat","Sun"].map(d => <div key={d} className="px-2 py-1">{d}</div>)}
          </div>
          <div className="grid grid-cols-7 gap-2">
            {grid.map((d, i) => {
              const iso = toISODate(d);
              const dayEvents = eventsByDate.get(iso) || [];
              return (
                 <div 
                   key={i} 
                   className={`rounded-2xl border p-2 min-h-28 flex flex-col cursor-pointer hover:shadow-sm transition-shadow ${inMonth(d)?'':'opacity-50'} ${isToday(d)?'border-primary':'border-muted'} ${draggedEvent ? 'border-dashed border-2 border-blue-400' : ''}`}
                   onClick={() => {
                     if (inMonth(d)) {
                       const clickedDate = toISODate(d);
                       setNewDate(clickedDate);
                       setNewTitle("");
                       setNewAccountKey("");
                       setNewImportant(false);
                       setNewStatus('planned');
                       // Focus on title input after a brief delay
                       setTimeout(() => {
                         const titleInput = document.querySelector('input[placeholder*="site visit"]') as HTMLInputElement;
                         titleInput?.focus();
                       }, 100);
                     }
                   }}
                   onDragOver={(e) => {
                     if (draggedEvent && inMonth(d)) {
                       e.preventDefault();
                     }
                   }}
                   onDrop={(e) => {
                     e.preventDefault();
                     if (draggedEvent && inMonth(d)) {
                       const newDate = toISODate(d);
                       updateEvent(draggedEvent.id, { date: newDate });
                       setDraggedEvent(null);
                     }
                   }}
                 >
                  <div className="flex items-center justify-between text-xs">
                    <div className="font-medium">{d.getDate()}</div>
                    <div className="flex gap-1">
                      {dayEvents.some(e=>e.important) && <Badge variant="destructive" className="px-1">!</Badge>}
                      {dayEvents.length>0 && <Badge variant="secondary" className="px-1">{dayEvents.length}</Badge>}
                    </div>
                  </div>
                   <div className="mt-2 space-y-1">
                     {dayEvents.slice(0,3).map(ev => (
                       <div 
                         key={ev.id}
                         draggable
                         onDragStart={() => setDraggedEvent(ev)}
                         onDragEnd={() => setDraggedEvent(null)}
                         className={`text-xs rounded-lg px-2 py-1 border cursor-move hover:shadow-sm transition-all ${ev.important?'border-destructive/60 bg-destructive/10':getStatusColor(ev.status)} ${draggedEvent?.id === ev.id ? 'opacity-50' : ''}`}
                         onClick={(e) => {
                           e.stopPropagation();
                           setSelectedEvent(ev);
                         }}
                       >
                         <div className="flex items-center gap-1">
                           {getStatusIcon(ev.status)}
                           <div className="font-medium truncate flex-1">{ev.title}</div>
                         </div>
                         {ev.accountKey && <div className="text-[10px] text-muted-foreground">{ev.accountKey}</div>}
                         <div className="flex gap-1 mt-1">
                           <Button 
                             size="icon" 
                             variant="ghost" 
                             className="h-6 w-6" 
                             onClick={(e) => {
                               e.stopPropagation();
                               deleteEvent(ev.id);
                             }}
                           >
                             <Trash2 className="h-3 w-3"/>
                           </Button>
                         </div>
                       </div>
                     ))}
                     {dayEvents.length>3 && <div className="text-[10px] text-muted-foreground">+{dayEvents.length-3} more</div>}
                   </div>
                </div>
              );
            })}
          </div>

          <Separator className="my-4"/>

           <div className="grid md:grid-cols-6 gap-3 items-end">
             <div className="grid gap-2">
               <Label>Title</Label>
               <Input value={newTitle} onChange={e=>setNewTitle(e.target.value)} placeholder="e.g. Hydro‑Québec site visit"/>
             </div>
             <div className="grid gap-2">
               <Label>Date</Label>
               <Input type="date" value={newDate} onChange={e=>setNewDate(e.target.value)} />
             </div>
             <div className="grid gap-2">
               <Label>Account (optional)</Label>
               <Select value={newAccountKey} onValueChange={setNewAccountKey}>
                 <SelectTrigger><SelectValue placeholder="Link to account"/></SelectTrigger>
                 <SelectContent>
                   {accounts.map(a => <SelectItem key={a.id} value={a.key}>{a.name}</SelectItem>)}
                 </SelectContent>
               </Select>
             </div>
             <div className="grid gap-2">
               <Label>Status</Label>
               <Select value={newStatus} onValueChange={(v: Event['status']) => setNewStatus(v)}>
                 <SelectTrigger><SelectValue/></SelectTrigger>
                 <SelectContent>
                   <SelectItem value="planned">Planned</SelectItem>
                   <SelectItem value="in-development">In Development</SelectItem>
                   <SelectItem value="ongoing">Ongoing</SelectItem>
                   <SelectItem value="finalised">Finalised</SelectItem>
                   <SelectItem value="on-hold">On Hold</SelectItem>
                   <SelectItem value="cancelled">Cancelled</SelectItem>
                 </SelectContent>
               </Select>
             </div>
             <div className="flex items-center gap-2">
               <Checkbox id="imp" checked={newImportant} onCheckedChange={(v)=>setNewImportant(!!v)}/>
               <Label htmlFor="imp">Important</Label>
             </div>
             <Button 
               className="w-full" 
               disabled={!newTitle.trim()}
               onClick={() => { 
                 if (!newTitle.trim()) return; 
                 addEvent({ 
                   title: newTitle.trim(), 
                   date: newDate, 
                   allDay: true, 
                   accountKey: newAccountKey || undefined, 
                   important: newImportant,
                   status: newStatus
                 }); 
                 setNewTitle(""); 
                 setNewAccountKey(""); 
                 setNewImportant(false);
                 setNewStatus('planned');
                 // Show success feedback
                 setTimeout(() => {
                   alert(`Event "${newTitle.trim()}" added successfully!`);
                 }, 100);
               }}
             >
               Add event
             </Button>
           </div>

        </CardContent>

        {/* Event Details Dialog */}
        <Dialog open={!!selectedEvent} onOpenChange={() => setSelectedEvent(null)}>
          <DialogContent className="max-w-3xl max-h-[80vh] overflow-y-auto">
            <DialogHeader>
              <DialogTitle className="flex items-center gap-2">
                <CalendarIcon className="h-5 w-5"/>
                Event Details
              </DialogTitle>
            </DialogHeader>
            {selectedEvent && (
              <Tabs defaultValue="details" className="pt-2">
                <TabsList className="mb-4">
                  <TabsTrigger value="details">Details</TabsTrigger>
                  <TabsTrigger value="materials">Materials</TabsTrigger>
                </TabsList>
                
                <TabsContent value="details" className="space-y-4">
                  <div className="grid gap-2">
                    <Label>Title</Label>
                    <div className="p-2 bg-muted/50 rounded border">{selectedEvent.title}</div>
                  </div>
                  <div className="grid gap-2">
                    <Label>Date</Label>
                    <div className="p-2 bg-muted/50 rounded border">
                      {new Date(selectedEvent.date).toLocaleDateString(undefined, { 
                        weekday: 'long', 
                        year: 'numeric', 
                        month: 'long', 
                        day: 'numeric' 
                      })}
                    </div>
                  </div>
                  {selectedEvent.accountKey && (
                    <div className="grid gap-2">
                      <Label>Account</Label>
                      <div className="p-2 bg-muted/50 rounded border">
                        {accounts.find(a => a.key === selectedEvent.accountKey)?.name || selectedEvent.accountKey}
                      </div>
                    </div>
                  )}
                  {selectedEvent.description && (
                    <div className="grid gap-2">
                      <Label>Description</Label>
                      <div className="p-2 bg-muted/50 rounded border">{selectedEvent.description}</div>
                    </div>
                  )}
                   <div className="grid grid-cols-2 gap-4">
                     <div className="flex items-center gap-2">
                       <Label>Status</Label>
                       <div className="flex items-center gap-2">
                         {getStatusIcon(selectedEvent.status)}
                         <Badge variant="secondary" className={getStatusColor(selectedEvent.status)}>
                           {selectedEvent.status?.replace('-', ' ') || 'planned'}
                         </Badge>
                       </div>
                     </div>
                     <div className="flex items-center gap-2">
                       <Label>Important</Label>
                       <Badge variant={selectedEvent.important ? "destructive" : "secondary"}>
                         {selectedEvent.important ? "Yes" : "No"}
                       </Badge>
                     </div>
                   </div>
                   
                   <div className="grid gap-2">
                     <Label>Update Status</Label>
                     <Select 
                       value={selectedEvent.status || 'planned'} 
                       onValueChange={(v: Event['status']) => updateEvent(selectedEvent.id, { status: v })}
                     >
                       <SelectTrigger>
                         <SelectValue/>
                       </SelectTrigger>
                       <SelectContent>
                         <SelectItem value="planned">Planned</SelectItem>
                         <SelectItem value="in-development">In Development</SelectItem>
                         <SelectItem value="ongoing">Ongoing</SelectItem>
                         <SelectItem value="finalised">Finalised</SelectItem>
                         <SelectItem value="on-hold">On Hold</SelectItem>
                         <SelectItem value="cancelled">Cancelled</SelectItem>
                       </SelectContent>
                     </Select>
                   </div>
                </TabsContent>

                <TabsContent value="materials" className="space-y-4">
                  <div className="flex items-center justify-between">
                    <div className="text-sm text-muted-foreground">
                      Upload materials specific to this event
                    </div>
                    <div className="relative">
                      <input 
                        id={`upload-event-${selectedEvent.id}`}
                        className="hidden" 
                        type="file" 
                        multiple 
                        accept=".pdf,.doc,.docx,.ppt,.pptx,.jpg,.jpeg,.png,.zip,.txt"
                        onChange={(e) => e.target.files && handleUploadEventFiles(selectedEvent.id, e.target.files)} 
                      />
                      <Button 
                        size="sm" 
                        className="gap-2" 
                        onClick={() => {
                          document.getElementById(`upload-event-${selectedEvent.id}`)?.click();
                        }}
                      >
                        <Upload className="h-4 w-4"/>Upload Files
                      </Button>
                    </div>
                  </div>
                  
                  <Separator/>
                  
                  <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
                    {(selectedEvent.materials || []).slice().sort((a,b)=>(b.createdAt||0)-(a.createdAt||0)).map(m => (
                      <Card key={m.id} className="border-dashed hover:shadow-md transition-shadow">
                        <CardHeader className="pb-2">
                          <CardTitle className="text-sm flex items-center gap-2">
                            <FileText className="h-4 w-4 text-primary"/>
                            <span className="truncate">{m.filename}</span>
                          </CardTitle>
                        </CardHeader>
                         <CardContent className="pt-0">
                           <div className="text-xs text-muted-foreground mb-2">
                             {formatSize(m.size)} · {new Date(m.createdAt).toLocaleString()}
                           </div>
                           {m.type && (
                             <Badge variant="outline" className="text-xs mb-2">
                               {m.type.split('/')[1]?.toUpperCase() || m.type}
                             </Badge>
                           )}
                           
                           {/* Event Material Preview */}
                           {m.type?.includes('pdf') ? (
                             <Dialog>
                               <DialogTrigger asChild>
                                 <div className="mb-3 cursor-pointer hover:opacity-80 transition-opacity">
                                   <iframe 
                                     src={m.blobUrl} 
                                     className="w-full h-24 border rounded pointer-events-none"
                                     title={`Preview of ${m.filename}`}
                                   />
                                 </div>
                               </DialogTrigger>
                               <DialogContent className="max-w-4xl max-h-[80vh]">
                                 <DialogHeader>
                                   <DialogTitle>{m.filename}</DialogTitle>
                                 </DialogHeader>
                                 <div className="mt-4">
                                   <iframe 
                                     src={m.blobUrl} 
                                     className="w-full h-96 border rounded"
                                     title={`Full preview of ${m.filename}`}
                                   />
                                 </div>
                               </DialogContent>
                             </Dialog>
                           ) : m.type?.startsWith('image/') ? (
                             <Dialog>
                               <DialogTrigger asChild>
                                 <div className="mb-3 cursor-pointer hover:opacity-80 transition-opacity">
                                   <img 
                                     src={m.blobUrl} 
                                     alt={m.filename}
                                     className="w-full h-24 object-cover border rounded"
                                   />
                                 </div>
                               </DialogTrigger>
                               <DialogContent className="max-w-4xl max-h-[80vh]">
                                 <DialogHeader>
                                   <DialogTitle>{m.filename}</DialogTitle>
                                 </DialogHeader>
                                 <div className="mt-4">
                                   <img 
                                     src={m.blobUrl} 
                                     alt={m.filename}
                                     className="w-full max-h-96 object-contain border rounded"
                                   />
                                 </div>
                               </DialogContent>
                             </Dialog>
                           ) : (
                             <div className="mb-3 flex items-center justify-center h-24 border rounded bg-muted/20">
                               <FileText className="h-6 w-6 text-muted-foreground"/>
                             </div>
                           )}
                           
                           <div className="flex items-center gap-2">
                             <a href={m.blobUrl} download={m.filename} className="inline-flex">
                               <Button variant="outline" size="sm" className="gap-2">
                                 <Download className="h-4 w-4"/>Download
                               </Button>
                             </a>
                             <Button 
                               variant="ghost" 
                               size="sm" 
                               onClick={() => removeEventMaterial(selectedEvent.id, m.id)} 
                               className="text-destructive hover:text-destructive"
                             >
                               Remove
                             </Button>
                           </div>
                         </CardContent>
                      </Card>
                    ))}
                    {(!selectedEvent.materials || selectedEvent.materials.length === 0) && (
                      <div className="text-sm text-muted-foreground p-4 col-span-full">
                        No materials uploaded for this event yet.
                      </div>
                    )}
                  </div>
                </TabsContent>
              </Tabs>
            )}
            <DialogFooter>
              <Button variant="outline" onClick={() => setSelectedEvent(null)}>Close</Button>
              <Button variant="destructive" onClick={() => {
                if (selectedEvent) {
                  deleteEvent(selectedEvent.id);
                  setSelectedEvent(null);
                }
              }}>
                Delete Event
              </Button>
            </DialogFooter>
          </DialogContent>
        </Dialog>

      </Card>
    );
  }

  return (
    <div className="p-4 md:p-6 max-w-[1400px] mx-auto">
      <header className="flex items-center justify-between mb-4">
        <div className="flex items-center gap-3">
          <div className="text-xl font-semibold tracking-tight">Customer Engagement & Event Tool</div>
          <Badge variant="secondary" className="rounded-full">Prototype</Badge>
        </div>
        <div className="flex items-center gap-2">
          <div className="relative">
            <Search className="absolute left-2 top-2.5 h-4 w-4 text-muted-foreground"/>
            <Input value={search} onChange={(e)=>setSearch(e.target.value)} placeholder="Search accounts…" className="pl-8 w-[260px]"/>
          </div>
          <FilterMenu/>
          <CreateAccountDialog/>
          <ProfileSheet/>
        </div>
      </header>

      <main className="grid grid-cols-1 lg:grid-cols-3 gap-4">
        <div className="lg:col-span-1"><AccountList/></div>
        <div className="lg:col-span-2 grid grid-rows-2 gap-4 min-h-[720px]">
          <div className="row-span-1"><AccountDetail/></div>
          <div className="row-span-1"><CalendarView/></div>
        </div>
      </main>

      <footer className="mt-6 text-xs text-muted-foreground">
        Data persists in your browser (localStorage). For production, swap to your API or Supabase/Firestore.
      </footer>
    </div>
  );
}