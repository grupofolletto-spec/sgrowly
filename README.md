# sgrowly
import React from "react"; import { Button } from "@/components/ui/button"; import { Card, CardContent } from "@/components/ui/card";

export default function HomePage() { return ( <div className="min-h-screen bg-white text-gray-800 p-6"> <header className="text-center mb-12"> <h1 className="text-4xl font-bold mb-2">Growlyn: seu negócio online com visual profissional</h1> <p className="text-lg text-gray-600"> Sites e lojas virtuais para pequenos lojistas na Europa e EUA </p> <div className="mt-4 flex justify-center gap-4"> <Button>Peça um orçamento</Button> <Button variant="outline">Ver planos</Button> </div> </header>

<section className="mb-16">
    <h2 className="text-2xl font-semibold text-center mb-8">Nossos Serviços</h2>
    <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
      <Card>
        <CardContent className="p-4">
          <h3 className="font-bold text-lg mb-2">Site Institucional</h3>
          <p>Página profissional para apresentar sua marca e atrair clientes.</p>
        </CardContent>
      </Card>
      <Card>
        <CardContent className="p-4">
          <h3 className="font-bold text-lg mb-2">Loja Virtual</h3>
          <p>Lojas completas com carrinho, pagamentos e integração com redes sociais.</p>
        </CardContent>
      </Card>
      <Card>
        <CardContent className="p-4">
          <h3 className="font-bold text-lg mb-2">Manutenção Mensal</h3>
          <p>Atualizações e suporte contínuo para manter seu site funcionando bem.</p>
        </CardContent>
      </Card>
    </div>
  </section>

  <section className="mb-16 text-center">
    <h2 className="text-2xl font-semibold mb-8">Planos</h2>
    <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
      <Card>
        <CardContent className="p-4">
          <h3 className="text-xl font-bold mb-2">Bronze</h3>
          <p>Site de 1 página</p>
          <p className="mt-2 font-semibold">$150</p>
        </CardContent>
      </Card>
      <Card>
        <CardContent className="p-4">
          <h3 className="text-xl font-bold mb-2">Prata</h3>
          <p>Site com até 5 páginas</p>
          <p className="mt-2 font-semibold">$250</p>
        </CardContent>
      </Card>
      <Card>
        <CardContent className="p-4">
          <h3 className="text-xl font-bold mb-2">Ouro</h3>
          <p>Loja virtual até 30 produtos</p>
          <p className="mt-2 font-semibold">$400</p>
        </CardContent>
      </Card>
      <Card>
        <CardContent className="p-4">
          <h3 className="text-xl font-bold mb-2">Extra</h3>
          <p>Suporte e manutenção</p>
          <p className="mt-2 font-semibold">$50/mês</p>
        </CardContent>
      </Card>
    </div>
  </section>

  <section className="mb-16 text-center">
    <h2 className="text-2xl font-semibold mb-8">Fale Conosco</h2>
    <form className="max-w-xl mx-auto grid gap-4">
      <input type="text" placeholder="Nome" className="p-2 border rounded" />
      <input type="email" placeholder="E-mail" className="p-2 border rounded" />
      <input type="text" placeholder="WhatsApp" className="p-2 border rounded" />
      <select className="p-2 border rounded">
        <option>Tipo de projeto</option>
        <option>Site</option>
        <option>Loja</option>
        <option>Outro</option>
      </select>
      <textarea placeholder="Mensagem" rows={4} className="p-2 border rounded" />
      <Button type="submit">Enviar</Button>
    </form>
  </section>

  <footer className="text-center text-gray-500 text-sm">
    © 2025 Growlyn — Todos os direitos reservados
  </footer>
</div>

); }
