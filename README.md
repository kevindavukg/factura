import React, { useState, useEffect } from "react";
import { Document, Page, Text, View, StyleSheet } from "@react-pdf/renderer";
import { PDFDownloadLink } from "@react-pdf/renderer";
import { Plus, Trash2 } from "lucide-react";

type Item = {
  id: number;
  description: string;
  quantity: number; // en kg
  price: number; // precio por kg
  amount: number; // quantity * price
};

type ClientData = {
  name: string;
  address: string;
  email: string;
  phone: string;
};

const IVA_RATE = 0.21;

const styles = StyleSheet.create({
  page: {
    padding: 30,
    fontSize: 12,
    fontFamily: "Helvetica",
  },
  logo: {
    width: 100,
    height: 50,
    marginBottom: 10,
  },
  header: {
    flexDirection: "row",
    justifyContent: "space-between",
    marginBottom: 20,
  },
  companyInfo: {
    fontSize: 10,
  },
  clientInfo: {
    marginBottom: 20,
  },
  tableHeader: {
    flexDirection: "row",
    borderBottomWidth: 1,
    borderBottomColor: "#000",
    borderBottomStyle: "solid",
    paddingBottom: 5,
    marginBottom: 5,
  },
  tableRow: {
    flexDirection: "row",
    borderBottomWidth: 0.5,
    borderBottomColor: "#ccc",
    borderBottomStyle: "solid",
    paddingVertical: 3,
  },
  descriptionCol: { width: "40%" },
  qtyCol: { width: "15%", textAlign: "right" },
  priceCol: { width: "20%", textAlign: "right" },
  amountCol: { width: "25%", textAlign: "right" },
  totals: {
    marginTop: 10,
    flexDirection: "column",
    alignItems: "flex-end",
  },
  footer: {
    marginTop: 30,
    fontSize: 8,
    textAlign: "center",
    color: "#888",
  },
});

const InvoicePDF = ({
  items,
  client,
  invoiceNumber,
  date,
}: {
  items: Item[];
  client: ClientData;
  invoiceNumber: string;
  date: string;
}) => {
  const subtotal = items.reduce((acc, i) => acc + i.amount, 0);
  const iva = subtotal * IVA_RATE;
  const total = subtotal + iva;

  return (
    <Document>
      <Page size="A4" style={styles.page}>
        {/* Header */}
        <View style={styles.header}>
          <View>
            {/* Logo placeholder */}
            <Text style={{ fontSize: 20, fontWeight: "bold", marginBottom: 5 }}>
              LOGO
            </Text>
            <Text style={styles.companyInfo}>Empresa Ejemplo S.A.</Text>
            <Text style={styles.companyInfo}>Calle Falsa 123, Ciudad</Text>
            <Text style={styles.companyInfo}>email@empresa.com</Text>
            <Text style={styles.companyInfo}>+34 600 123 456</Text>
          </View>
          <View style={{ textAlign: "right" }}>
            <Text>Factura Nº: {invoiceNumber}</Text>
            <Text>Fecha: {date}</Text>
          </View>
        </View>

        {/* Cliente */}
        <View style={styles.clientInfo}>
          <Text style={{ fontWeight: "bold", marginBottom: 3 }}>Cliente:</Text>
          <Text>{client.name}</Text>
          <Text>{client.address}</Text>
          <Text>{client.email}</Text>
          <Text>{client.phone}</Text>
        </View>

        {/* Tabla de ítems */}
        <View>
          <View style={styles.tableHeader}>
            <Text style={styles.descriptionCol}>Descripción</Text>
            <Text style={styles.qtyCol}>Cantidad (kg)</Text>
            <Text style={styles.priceCol}>Precio/kg (€)</Text>
            <Text style={styles.amountCol}>Importe (€)</Text>
          </View>
          {items.map((item) => (
            <View key={item.id} style={styles.tableRow}>
              <Text style={styles.descriptionCol}>{item.description}</Text>
              <Text style={styles.qtyCol}>{item.quantity.toFixed(2)}</Text>
              <Text style={styles.priceCol}>{item.price.toFixed(2)}</Text>
              <Text style={styles.amountCol}>{item.amount.toFixed(2)}</Text>
            </View>
          ))}
        </View>

        {/* Totales */}
        <View style={styles.totals}>
          <Text>Subtotal: € {subtotal.toFixed(2)}</Text>
          <Text>IVA (21%): € {iva.toFixed(2)}</Text>
          <Text style={{ fontWeight: "bold" }}>Total: € {total.toFixed(2)}</Text>
        </View>

        {/* Pie de página */}
        <View style={styles.footer}>
          <Text>Factura generada automáticamente. Gracias por su compra.</Text>
          <Text>Condiciones legales y políticas de privacidad aplican.</Text>
        </View>
      </Page>
    </Document>
  );
};

export default function App() {
  const [items, setItems] = useState<Item[]>([
    { id: 1, description: "", quantity: 0, price: 0, amount: 0 },
  ]);
  const [client, setClient] = useState<ClientData>({
    name: "",
    address: "",
    email: "",
    phone: "",
  });
  const [subtotal, setSubtotal] = useState(0);
  const [iva, setIva] = useState(0);
  const [total, setTotal] = useState(0);
  const [errors, setErrors] = useState<{ [key: string]: string }>({});

  // Actualizar importes y totales
  useEffect(() => {
    const newItems = items.map((item) => ({
      ...item,
      amount: item.quantity * item.price,
    }));
    setItems(newItems);

    const newSubtotal = newItems.reduce((acc, i) => acc + i.amount, 0);
    setSubtotal(newSubtotal);
    setIva(newSubtotal * IVA_RATE);
    setTotal(newSubtotal * (1 + IVA_RATE));
  }, [items.length]); // Solo cuando cambian ítems (añadir/eliminar)

  // Actualizar importes cuando cambian cantidad o precio
  const updateItem = (id: number, field: keyof Omit<Item, "id" | "amount">, value: string) => {
    setItems((old) =>
      old.map((item) => {
        if (item.id === id) {
          let valNum = field === "description" ? value : parseFloat(value);
          if (field !== "description" && (isNaN(valNum) || valNum < 0)) valNum = 0;
          const updated = { ...item, [field]: valNum };
          updated.amount = updated.quantity * updated.price;
          return updated;
        }
        return item;
      })
    );
  };

  // Validar campos
  const validate = () => {
    const newErrors: { [key: string]: string } = {};
    if (!client.name.trim()) newErrors.clientName = "Nombre del cliente es obligatorio";
    if (!client.email.trim()) newErrors.clientEmail = "Email del cliente es obligatorio";
    items.forEach((item, idx) => {
      if (!item.description.trim()) newErrors[`desc${item.id}`] = "Descripción es obligatoria";
      if (item.quantity <= 0) newErrors[`qty${item.id}`] = "Cantidad debe ser mayor que 0";
      if (item.price <= 0) newErrors[`price${item.id}`] = "Precio debe ser mayor que 0";
    });
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  // Añadir ítem
  const addItem = () => {
    setItems((old) => [
      ...old,
      { id: old.length ? old[old.length - 1].id + 1 : 1, description: "", quantity: 0, price: 0, amount: 0 },
    ]);
  };

  // Eliminar ítem
  const removeItem = (id: number) => {
    setItems((old) => old.filter((item) => item.id !== id));
  };

  // Actualizar totales cuando cambian cantidad o precio o descripción
  useEffect(() => {
    const newSubtotal = items.reduce((acc, i) => acc + i.amount, 0);
    setSubtotal(newSubtotal);
    setIva(newSubtotal * IVA_RATE);
    setTotal(newSubtotal * (1 + IVA_RATE));
  }, [items]);

  // Generar número de factura y fecha
  const invoiceNumber = `F-${new Date().getFullYear()}${(Math.random() * 10000).toFixed(0)}`;
  const date = new Date().toLocaleDateString();

  return (
    <div className="min-h-screen bg-background p-4 max-w-5xl mx-auto">
      {/* Header */}
      <header className="flex flex-col md:flex-row justify-between items-center mb-6 bg-card p-4 rounded shadow">
        <div className="text-primary font-bold text-2xl mb-2 md:mb-0">LOGO</div>
        <div className="text-text-muted-foreground text-sm text-center md:text-right">
          <p>Empresa Ejemplo S.A.</p>
          <p>Calle Falsa 123, Ciudad</p>
          <p>email@empresa.com</p>
          <p>+34 600 123 456</p>
        </div>
      </header>

      {/* Datos del cliente */}
      <section className="bg-card p-4 rounded shadow mb-6">
        <h2 className="text-lg font-semibold mb-4">Datos del Cliente</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label className="block font-medium mb-1">
              Nombre <span className="text-red-500">*</span>
            </label>
            <input
              type="text"
              className={`w-full border border-border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-primary ${
                errors.clientName ? "border-red-500" : ""
              }`}
              value={client.name}
              onChange={(e) => setClient({ ...client, name: e.target.value })}
            />
            {errors.clientName && <p className="text-red-500 text-sm mt-1">{errors.clientName}</p>}
          </div>
          <div>
            <label className="block font-medium mb-1">Dirección</label>
            <input
              type="text"
              className="w-full border border-border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-primary"
              value={client.address}
              onChange={(e) => setClient({ ...client, address: e.target.value })}
            />
          </div>
          <div>
            <label className="block font-medium mb-1">
              Email <span className="text-red-500">*</span>
            </label>
            <input
              type="email"
              className={`w-full border border-border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-primary ${
                errors.clientEmail ? "border-red-500" : ""
              }`}
              value={client.email}
              onChange={(e) => setClient({ ...client, email: e.target.value })}
            />
            {errors.clientEmail && <p className="text-red-500 text-sm mt-1">{errors.clientEmail}</p>}
          </div>
          <div>
            <label className="block font-medium mb-1">Teléfono</label>
            <input
              type="tel"
              className="w-full border border-border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-primary"
              value={client.phone}
              onChange={(e) => setClient({ ...client, phone: e.target.value })}
            />
          </div>
        </div>
      </section>

      {/* Tabla de ítems */}
      <section className="bg-card p-4 rounded shadow mb-6 overflow-x-auto">
        <h2 className="text-lg font-semibold mb-4">Ítems de Factura</h2>
        <table className="w-full min-w-[600px] border-collapse">
          <thead>
            <tr className="border-b border-border text-text-muted-foreground">
              <th className="text-left px-3 py-2">Descripción <span className="text-red-500">*</span></th>
              <th className="text-right px-3 py-2">Cantidad (kg) <span className="text-red-500">*</span></th>
              <th className="text-right px-3 py-2">Precio por kg (€) <span className="text-red-500">*</span></th>
              <th className="text-right px-3 py-2">Importe (€)</th>
              <th className="px-3 py-2">Acción</th>
            </tr>
          </thead>
          <tbody>
            {items.map((item, idx) => (
              <tr key={item.id} className="border-b border-border hover:bg-background">
                <td className="px-3 py-2">
                  <input
                    type="text"
                    className={`w-full border border-border rounded px-2 py-1 focus:outline-none focus:ring-2 focus:ring-primary ${
                      errors[`desc${item.id}`] ? "border-red-500" : ""
                    }`}
                    value={item.description}
                    onChange={(e) => updateItem(item.id, "description", e.target.value)}
                  />
                  {errors[`desc${item.id}`] && (
                    <p className="text-red-500 text-xs mt-1">{errors[`desc${item.id}`]}</p>
                  )}
                </td
